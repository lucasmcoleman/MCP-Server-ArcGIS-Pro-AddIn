# ArcGIS Pro MCP Bridge

An [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server that lets MCP clients — Claude Code, GitHub Copilot Agent Mode, M365 Copilot Studio, Anthropic API integrations, anything that speaks MCP — drive **ArcGIS Pro** in real time. The server brokers calls over a named pipe to an in-process Pro Add-In, exposing **83 tools** spanning layer introspection, map operations, editing, symbology, project lifecycle, geoprocessing (with dynamic tool-schema discovery), ModelBuilder, layout production, an in-process **Python/arcpy escape hatch**, and **map-view capture** so the agent can literally see the map it's making.

Two transports are supported in the same binary:
- **stdio** (default) — for local clients that spawn the server as a subprocess (`.mcp.json` in Claude Code, etc.)
- **Streamable HTTP** — opt-in via `--http` or `MCP_TRANSPORT=http`, for remote clients like M365 Copilot Studio that require an HTTPS endpoint. Includes constant-time `X-Api-Key` authentication.

---

## What it does

- **Drive Pro from natural language.** Ask the agent to "buffer the West Coast states by 50 miles, dissolve, calculate area in square miles, then export a PDF" and it chains the right MCP tools together.
- **83 first-class tools** across 12 domains (full list below). All return structured JSON, not opaque strings — agents can introspect errors and chain operations programmatically.
- **The agent can SEE the map.** `capture_map_view` exports the live map view to PNG; combined with symbology/labeling/layout tools this closes the see-act-verify loop for cartography.
- **Full arcpy access.** `execute_python` runs arbitrary Python in-process in Pro's embedded interpreter — `arcpy.mp.ArcGISProject('CURRENT')` manipulates the open project, stdout is captured, tracebacks come back for self-correction.
- **GP tool self-service.** `describe_gp_tool` / `search_gp_tools` read Pro's installed system-toolbox metadata at runtime, so the agent gets exact positional signatures, types, coded-value domains, and defaults for ~1,700 system tools instead of guessing.
- **Multi-Pro routing — one agent per Pro instance.** Each Pro instance binds a per-PID pipe and writes a registry entry. Set `ARCGIS_PROJECT` to strictly pin an agent's server to the instance holding that project (no silent fallback to the wrong Pro); unpinned servers follow the most-recently-started instance. `list_bridges` enumerates what's live.
- **Survives Pro restarts mid-session.** The MCP server re-discovers the live pipe on every request, so closing and reopening Pro doesn't require restarting your MCP client.
- **Robust error handling.** Silent failures fail loud (`Layer not found: X` instead of `0`); slow operations don't time out prematurely (default 120s); typed-return tools surface bridge errors as structured JSON instead of getting swallowed by the MCP SDK's generic-error wrapper.

See [`CHANGELOG.md`](CHANGELOG.md) for the evolution from a basic pipe demo to the current state.

---

## Architecture

```
   ┌─────────────────────┐    stdio (JSON-RPC)    ┌──────────────────────┐
   │  MCP Client         │◀──────────────────────▶│  ArcGisMcpServer.exe │
   │  (Claude Code,      │                        │  (.NET 8 console)    │
   │   Copilot Agent…)   │                        │                      │
   └─────────────────────┘                        │  - 83 [McpServerTool]│
                                                  │    methods           │
                                                  │  - BridgeClient      │
                                                  │  - BridgeDiscovery   │
                                                  └──────────┬───────────┘
                                                             │
                                          named pipe `ArcGisProBridge_<PID>`
                                                             │
                                                             ▼
                                                  ┌──────────────────────┐
                                                  │ ArcGIS Pro process   │
                                                  │ (per-instance PID)   │
                                                  │                      │
                                                  │  ┌────────────────┐  │
                                                  │  │ APBridgeAddIn  │  │
                                                  │  │ Module1 +      │  │
                                                  │  │ ProBridgeService│  │
                                                  │  └────────────────┘  │
                                                  └──────────────────────┘

                                                             │
                                                             ▼
                                  registry: %LOCALAPPDATA%\ArcGisMcpBridge\<PID>.json
```

**Discovery contract:** Each Pro instance, on Add-In load, writes a JSON file at `%LOCALAPPDATA%\ArcGisMcpBridge\<PID>.json` describing its `pid`, `pipeName`, `projectPath`, `projectName`, and `startedUtc`. On every MCP tool call, `BridgeDiscovery.Discover()` reads that directory, filters out dead PIDs (cleaning them up), and selects:
1. If `$env:ARCGIS_PROJECT` is set, the pin is **strict**: only a bridge with that project open is eligible (case-insensitive; bare name, `name.aprx`, or full path all match). No match → the request fails with a structured error listing the live instances — a pinned server never silently routes to a different Pro.
2. Otherwise, the most-recently-started live bridge.
3. Unpinned with no entries: falls back to the legacy hard-coded `ArcGisProBridgePipe` (back-compat with pre-discovery Add-Ins).

### Multiple agents, multiple Pro instances

One agent per Pro instance is the supported concurrency model. Open each project in its **own Pro process** (e.g., double-click each `.aprx`), then pin each agent's MCP server in its workspace `.mcp.json`:

```jsonc
// workspace A                                  // workspace B
"env": { "ARCGIS_PROJECT": "ProjectA" }         "env": { "ARCGIS_PROJECT": "ProjectB" }
```

Each agent is deterministically routed to its own Pro instance for the life of the session — including across Pro restarts (discovery re-resolves on every call, matching by project name rather than PID). The `list_bridges` tool shows every live instance and which one the calling server routes to. Two agents inside the *same* Pro instance is not supported: most view/edit operations target the single active map view, and Pro serializes UI-thread and GP work internally anyway.

**One agent driving multiple Pro instances** — two ways:

1. **Dynamic (no config):** with an unpinned server, the agent calls `list_bridges` to see every live instance, then `select_bridge("ProjectB")` to route subsequent calls there, switching at will (`select_bridge()` returns to automatic routing). The selection is strict while set — a stale selection fails loudly instead of drifting to another instance.
2. **Static (config):** declare the server twice in one workspace's `.mcp.json`, each entry pinned to a different project — the agent gets two namespaced tool sets and can interleave calls without switching state:

```json
{
  "mcpServers": {
    "arcgis-a": {
      "command": "McpServer/ArcGisMcpServer/publish/ArcGisMcpServer.exe",
      "env": { "ARCGIS_PROJECT": "ProjectA" }
    },
    "arcgis-b": {
      "command": "McpServer/ArcGisMcpServer/publish/ArcGisMcpServer.exe",
      "env": { "ARCGIS_PROJECT": "ProjectB" }
    }
  }
}
```

The client spawns two server processes; the agent sees two namespaced tool sets (`mcp__arcgis-a__list_layers` vs `mcp__arcgis-b__list_layers`) and addresses each instance explicitly. Strict pinning guarantees the namespaces can never cross-route, and `select_bridge` is refused on env-pinned servers so the isolation holds. Prefer the static form when two instances are used heavily in one session; the dynamic form needs no setup. Useful for cross-project work — e.g., comparing data between projects, or copying models/symbology from one to the other.

---

## Available tools

All tools return JSON strings. Success returns the operation's data payload; failure returns `{"success":false,"op":"pro.X","error":"..."}` with the bridge's error text intact.

### Diagnostics
| Tool | Purpose |
|---|---|
| `ping` | Validate MCP server is alive (server-local, doesn't hit Pro) |
| `echo` | Round-trip test (server-local) |
| `list_bridges` | Enumerate live Pro instances + which one this server routes to (server-local) |
| `select_bridge` | Route subsequent calls to a specific Pro instance by project name; omit to return to auto routing. Refused when hard-pinned via `ARCGIS_PROJECT` (server-local) |
| `get_active_map_name` | Name of the active map view |
| `get_current_extent` | Viewport extent + SR (clamped to ±180/±90 for geographic SRs) |
| `get_view_diagnostics` | Raw Map/Extent/Camera state — for debugging projection/extent oddities |

### Layer introspection
| Tool | Purpose |
|---|---|
| `list_fields` | Schema of a feature layer: name, alias, type, length, nullable/editable flags |
| `get_layer_properties` | Layer metadata: type, source path, spatial reference, extent, visibility, feature count, geometry type |
| `read_layer_attributes` | Read up to N rows of attribute values as JSON; supports `fields`, `where`, `orderBy`, `limit`. Geometry/Blob/Raster fields excluded |
| `get_selected_features` | Read attribute values of currently-selected features only; same JSON shape as `read_layer_attributes` with added `selectedTotal` count |

### Map operations
| Tool | Purpose |
|---|---|
| `list_layers` | Layer names in the active map |
| `list_maps` | All maps in the project |
| `count_features` | Feature count for a layer (errors if not found) |
| `zoom_to_layer` | Zoom the active view to a layer's extent (errors if not found) |
| `select_by_attribute` | Select features via SQL WHERE clause |
| `clear_selection` | Clear selection on one layer or all layers |
| `add_layer_from_url` | Add a layer from a service URL |
| `add_layer_from_file` | Add a layer from a file path (.shp, .gdb FC, raster) |
| `remove_layer` | Remove a layer from the TOC (does not delete underlying data) |
| `rename_layer` | Rename a layer; Pro auto-uniquifies on conflict |
| `set_layer_visibility` | Show or hide a layer without removing it |
| `move_layer` | Move a layer to a new 0-based position in the TOC |
| `export_layer` | Export to feature class or shapefile |
| `add_point_features` | Insert new point features from `[{x, y, attributes}, ...]` JSON. Transactional — all or none. |
| `add_polygon_features` | Insert new polygon features from `[{vertices: [[x,y], ...], attributes}, ...]` JSON. Transactional. |

### Project lifecycle
| Tool | Purpose |
|---|---|
| `get_project_info` | Project name, .aprx path, default gdb/toolbox, counts, active map |
| `list_toolboxes` | Toolboxes referenced by the project |
| `create_project` | New project from optional template; saves current first |
| `open_project` | Open an .aprx; saves current first |
| `save_project` | Explicit `Project.Current.SaveAsync()` |

### Geoprocessing
| Tool | Purpose |
|---|---|
| `run_gp_tool` | Run any GP tool (`analysis.Buffer`, `management.AddField`, etc.). Positional params with `"#"` skip-sentinel, value-tables via two-level JSON arrays, optional per-call environment overrides (`extent`, `mask`, `cellSize`, ...). Returns derived output paths. |
| `describe_gp_tool` | Exact positional signature + types + domains + defaults for any of ~1,700 system tools (parsed live from Pro's installed toolbox metadata) |
| `search_gp_tools` | Keyword search across all system tool names |
| `execute_python` | Run arbitrary Python in Pro's embedded interpreter — full arcpy + `'CURRENT'` project access, stdout capture, traceback surfacing. Refused with a retry hint during the ~3-min post-launch Python warm-up window. |

### Vision & camera
| Tool | Purpose |
|---|---|
| `capture_map_view` | Export the active map view to PNG — the agent's eyes |
| `zoom_to_extent` / `zoom_to_scale` / `zoom_to_selected` | Camera control by bbox, scale denominator, or selection |
| `list_bookmarks` / `zoom_to_bookmark` / `create_bookmark` | Spatial bookmarks |

### Editing
| Tool | Purpose |
|---|---|
| `update_features` | Set attribute values on rows matched by WHERE or OID list (transactional, undo-able, 10k cap) |
| `delete_features` | Delete rows matched by WHERE or OID list (explicit filter required) |
| `add_polyline_features` | Insert polylines from `[{vertices: [[x,y],...], attributes}]` JSON (completes the point/polygon/polyline trio) |
| `save_edits` / `discard_edits` / `has_edits` | Edit-session control — edits persist only after `save_edits` |

### Symbology & display
| Tool | Purpose |
|---|---|
| `set_layer_renderer` | Simple (RGB fill/outline/size), unique-values, or graduated-colors renderers with color ramps |
| `get_layer_symbology` | Summary of the current renderer |
| `set_definition_query` | Persistently filter what a layer shows AND what GP sees |
| `set_layer_transparency` | 0–100 transparency |
| `set_labeling` | Labels on/off with a field shortcut or full Arcade expression |

### Map administration
| Tool | Purpose |
|---|---|
| `create_map` / `open_map_view` | Create maps; activate a map view (switches the implicit target of active-map tools) |
| `set_basemap` | Swap basemap layers by Esri basemap name |

### Analysis helpers
| Tool | Purpose |
|---|---|
| `get_field_statistics` | One-pass field profile: null/distinct counts, top values by frequency, min/max/mean — for grounding WHERE clauses in real values |
| `select_by_location` | Spatial selection (intersect, within-distance, contains, ...) returning the selected count |

### Catalog / data discovery
| Tool | Purpose |
|---|---|
| `list_gdb_contents` | Feature classes / tables / rasters in any file GDB — no map membership needed (verify GP outputs landed) |
| `describe_dataset` | Schema + SR + extent + row count of any dataset by path |

### Advanced
| Tool | Purpose |
|---|---|
| `bridge_op` | Raw escape hatch: call any Add-In op by name with JSON args (reach new ops before the MCP server is rebuilt) |

### ModelBuilder
| Tool | Purpose |
|---|---|
| `create_toolbox` | New empty `.atbx` |
| `list_models` | Tools (Model/Script) in a toolbox |
| `describe_model` | Full JSON definition of a model (inputs + steps + connections) |
| `create_model` | Build a model from a JSON definition |
| `update_model` | Replace a model's definition |
| `run_model` | Execute a model with parameters |

#### Model input schema

Each entry in a model definition's `inputs` array supports:

```jsonc
{
  "name":           "ZoneField",          // required
  "type":           "GPFeatureLayer",     // optional Pro datatype
  "dependencies":   ["CorridorLayer"],    // optional: declare Field deps; auto-types as Field
  "compositeTypes": ["GPTableView",       // optional: only when type == "GPComposite"
                     "GPRasterLayer",
                     "GPMosaicLayer"],
  "default":        "TieLineID",          // optional default value
  "displayName":    "Zone Field"          // optional GP-dialog label
}
```

Three patterns cover most cases:
- **Plain typed input** — `{name, type: "GPFeatureLayer"}` for a feature layer, `{name, type: "GPDouble", default: "50"}` for a numeric threshold, etc. Maps directly to Pro's datatype system.
- **Field that depends on a layer** — `{name: "ZoneField", dependencies: ["LayerParam"]}`. Writer emits Pro-native `Field`-typed parameter with `depends` array, so the GP validator can resolve field names against the layer's actual schema.
- **GPComposite slot input** (CalculateField.in_table, AddJoin.in_layer_or_view, Sort.in_dataset, etc.) — `{name, type: "GPComposite", compositeTypes: [...]}`. Required because Pro's composite slots have specific accepted-type lists; declaring `GPFeatureLayer` for a composite slot causes a runtime type mismatch.

`describe_model` round-trips all three: omitted-type signals slot-derived, `dependencies` and `compositeTypes` are surfaced when present.

### Layouts
| Tool | Purpose |
|---|---|
| `list_layouts` | Layouts in the project |
| `create_layout` | New blank layout (configurable size/orientation) |
| `open_layout` | Open the layout in a Pro pane |
| `list_layout_elements` | Map frames, text elements, etc. on a layout |
| `set_layout_text` | Update a text element's content |
| `add_map_frame_to_layout` | Place a map frame on a layout and bind it to a map |
| `add_legend` / `add_north_arrow` / `add_scale_bar` | Map surrounds bound to a frame (system style items) |
| `add_layout_text` | New free text element (title/credits) at top-left-inch coordinates |
| `set_map_frame_extent` | Point a frame's camera at a layer or explicit envelope |
| `export_layout` | PDF / PNG / JPG / TIFF / SVG export |

---

## Prerequisites

### To run the published exe (end users)

| Component | Version | Notes |
|---|---|---|
| Windows | 10/11 x64 | Published exe is self-contained; no .NET 8 runtime install needed |
| ArcGIS Pro | 3.6+ | Bridge Add-In requires Pro 3.6+ (`desktopVersion=3.6.59527` in `Config.daml`) |
| MCP client | Claude Code, Copilot Agent Mode, Claude Desktop, M365 Copilot Studio, etc. | Anything that speaks MCP stdio or Streamable HTTP |

### To build from source (developers)

| Component | Version | Notes |
|---|---|---|
| ArcGIS Pro SDK for .NET | matching Pro version | Installs as a VS extension |
| Visual Studio 2022 | 17.14+ for MCP Agent Mode in Copilot, any 17.x for Add-In dev | MSBuild from VS is required for the Add-In (NOT `dotnet build`) |
| .NET 8 SDK | 8.0+ | For building the MCP server |
| PowerShell | `pwsh` 7+ | For build scripts |

---

## Build & deploy

The project has two independently-built artifacts:

### 1. ArcGIS Pro Add-In (`AddIn/APBridgeAddIn/`)

**Important:** must be built with **MSBuild from Visual Studio**, not `dotnet build`. The Pro SDK uses `Esri.ProApp.SDK.Desktop.targets` which depends on `CodeTaskFactory` (MSBuild-only).

```powershell
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" `
  AddIn/APBridgeAddIn/APBridgeAddIn.csproj -p:Configuration=Debug
```

Output: `AddIn/APBridgeAddIn/bin/Debug/net8.0-windows8.0/APBridgeAddIn.esriAddinX` (a ZIP bundle with the DLL + manifest).

**Deploy** by copying that file to:
```
C:\Users\<you>\Documents\ArcGIS\AddIns\ArcGISPro\{c56ccfd4-f12a-4916-84c2-64248b3d746c}\APBridgeAddIn.esriAddinX
```
The GUID is the `AddInInfo id` from `Config.daml` — stable across builds. Pro de-dupes by GUID, only the highest-version copy loads.

`CS8632` warnings ("annotation for nullable reference types should only be used in a `#nullable` annotations context") are cosmetic — ignore them.

### 2. MCP Server (`McpServer/ArcGisMcpServer/`)

A single-file, self-contained, trimmed publish via the helper script:

```powershell
pwsh ./build-mcp-server.ps1
```

This runs `dotnet publish --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=true` to produce `McpServer/ArcGisMcpServer/publish/ArcGisMcpServer.exe` (~21 MB). The `.mcp.json` at the repo root points directly at this exe — no `dotnet run` wrapper, faster cold start. Because the build is self-contained, the resulting exe runs on Windows machines without any .NET install.

The script refuses to run if `ArcGisMcpServer.exe` is currently running (any Claude Code session attached holds the file lock). Close attached MCP clients first.

The csproj has `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, so any new code that introduces reflection-based JSON serialization (or other non-trim-safe patterns) will surface as an `IL2026` warning during normal `dotnet build`. Keep warnings at zero; the patterns in `Ipc/IpcModels.cs` (`McpJsonContext`/`IndentedJsonContext` source-gen) show how to register new types.

### 3. The close-restart cycle

When you change Add-In code, MCP-server code, or both, use the helper:

```powershell
# After editing code:
pwsh ./build-mcp-server.ps1            # rebuild MCP server (only if MCP code changed)

# Before reopening Pro / Claude Code:
pwsh ./restart-dev-cycle.ps1
```

`restart-dev-cycle.ps1`:
1. Verifies Pro is closed.
2. Stops the `ArcGisMcpServer-HTTP` scheduled task if running (releases the file lock on `publish-http/` for step 8). Skipped if no HTTP task is registered.
3. Verifies no other `ArcGisMcpServer.exe` is running (it would be held by a Claude Code session).
4. Locates MSBuild via `vswhere` and rebuilds the Pro Add-In to produce a fresh `.esriAddinX` bundle.
5. Wipes the per-user AssemblyCache for the Add-In GUID — Pro caches the extracted DLL there and may not re-extract on next launch if the cache is fresh.
6. Deploys the freshly-built `.esriAddinX` into the AddIns folder (`%USERPROFILE%\Documents\ArcGIS\AddIns\ArcGISPro\{GUID}\`).
7. Invokes `build-mcp-server.ps1` to publish a fresh single-file MCP server exe into `publish/`.
8. Copies the fresh exe to `publish-http/` so the HTTP server (Copilot Studio path) runs the same code as the stdio server.
9. Restarts the `ArcGisMcpServer-HTTP` scheduled task if it was running before.

Steps are ordered so a build failure (step 4) bails before the cache wipe (step 5), leaving the prior cache intact so the next Pro launch still works with the previously-deployed Add-In. If the script bails between steps 2 and 9 with the HTTP task stopped, it auto-restarts the task on exit so Copilot Studio is never left worse off than before the script ran.

After it finishes, reopen Claude Code (loads the new MCP exe), then reopen Pro (re-extracts the deployed `.esriAddinX`). The HTTP task is already restarted, so Copilot Studio sees the new tools immediately.

---

## Configuration

### `.mcp.json`

The repo root ships a working manifest pointing at the published exe:

```json
{
  "inputs": [],
  "servers": {
    "arcgis": {
      "type": "stdio",
      "command": "McpServer/ArcGisMcpServer/publish/ArcGisMcpServer.exe",
      "args": [],
      "env": {}
    }
  }
}
```

Add `env` overrides as needed (see below).

### Environment variables

Tunable from the `env` block of `.mcp.json` or the parent shell:

| Variable | Default | Purpose |
|---|---|---|
| `MCP_TRANSPORT` | _(unset)_ | Set to `http` (or pass `--http` flag) to bind Streamable HTTP at `/mcp`. Default is stdio. |
| `MCP_AUTH_TOKEN` | _(required in HTTP mode)_ | Bearer token expected in the `X-Api-Key` header. Server refuses to start in HTTP mode without it. Use a 256-bit random string. |
| `ASPNETCORE_URLS` | `http://127.0.0.1:5000` | HTTP listen URL(s). Loopback-only by default. Set to `http://0.0.0.0:5000` (or a specific LAN address) to accept connections from a reverse proxy on another host, and scope the Windows Firewall rule to that proxy. |
| `ARCGIS_MCP_PIPE_NAME` | _(unset)_ | Hard-code the pipe name, bypassing discovery. Use only for containers / non-standard deployments. |
| `ARCGIS_PROJECT` | _(unset)_ | Strict pin: route only to the Pro instance with this project open (bare name, `name.aprx`, or full path; case-insensitive). No match → requests fail with a structured error instead of falling back. Lets each agent session own one Pro instance; `select_bridge` cannot override it. |
| `ARCGIS_MCP_MAX_RETRIES` | `3` | Retries after the first attempt (for transient errors only — timeouts no longer retry, see below) |
| `ARCGIS_MCP_CONNECT_TIMEOUT_MS` | `5000` | Named-pipe `ConnectAsync` timeout |
| `ARCGIS_MCP_REQUEST_TIMEOUT_MS` | `120000` | End-to-end per-request timeout. Raised from 30s to 120s to handle slow Pro ops like `create_project` on a fresh template. |
| `ARCGIS_MCP_INITIAL_BACKOFF_MS` | `250` | First retry backoff (doubles each retry) |
| `ARCGIS_MCP_MAX_BACKOFF_MS` | `4000` | Cap for the exponential backoff |

**Timeout behavior:** A genuine handler timeout (the bridge stops responding) returns `{success:false, error:"timeout: ..."}` immediately rather than retrying for `MaxRetries × RequestTimeoutMs` more. Transient connection errors (pipe not yet up after a Pro restart, broken pipe mid-request) still retry with backoff.

### Targeting a specific Pro instance

Two ways:

**Project-name routing** — set in `.mcp.json`:
```json
{
  "servers": {
    "arcgis": {
      "command": "McpServer/ArcGisMcpServer/publish/ArcGisMcpServer.exe",
      "env": {
        "ARCGIS_PROJECT": "MyProject.aprx"
      }
    }
  }
}
```
The MCP server routes exclusively to the bridge whose live registry entry matches (the `.aprx` suffix is optional on either side). Multiple Claude Code sessions can each pin to a different project — one agent per Pro instance. If the pinned project isn't open anywhere, tool calls return a structured "pinned project not open" error naming the live instances (`list_bridges` shows the same view) rather than silently driving a different Pro.

**Pipe-name pinning** — for containers or scripted bridges:
```json
"env": { "ARCGIS_MCP_PIPE_NAME": "ArcGisProBridge_12345" }
```
Skips discovery entirely. Use sparingly; the per-request rediscovery is what makes Pro restarts transparent.

---

## Remote MCP (HTTP transport) for M365 Copilot Studio

The MCP server can expose itself over Streamable HTTP for remote clients that can't spawn a local subprocess — most notably **M365 Copilot Studio**, whose connectors call out from Microsoft's cloud and need a public HTTPS endpoint.

### Topology

```
M365 Copilot Studio (cloud)
        ↓ HTTPS (X-Api-Key header)
   yoursite.example.com  ← your reverse proxy (nginx/SWAG/Caddy)
                          terminates TLS, holds the Let's Encrypt cert
        ↓ HTTP (LAN)
   <Pro-machine-IP>:5000  ← ArcGisMcpServer.exe --http
        ↓ named pipe
   ArcGIS Pro + APBridgeAddIn
```

The MCP server must stay on the same machine as ArcGIS Pro (the named-pipe IPC can't traverse hosts). Use a reverse proxy on a separate always-on box (or a tunnel like Cloudflare Tunnel / Azure Dev Tunnels) to give the LAN-bound MCP server a public HTTPS face.

### Server side: starting in HTTP mode

```powershell
# Generate a strong token once, save in your password manager
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$token = [Convert]::ToBase64String($bytes)
Write-Output $token   # paste into password manager

# Persist for future processes
[Environment]::SetEnvironmentVariable("MCP_AUTH_TOKEN", $token, "User")

# Launch (token is auto-inherited by new shells; older shells need a refresh)
$env:MCP_AUTH_TOKEN = $token
McpServer\ArcGisMcpServer\publish\ArcGisMcpServer.exe --http
```

The server will refuse to start if `MCP_AUTH_TOKEN` is unset. Default bind is `http://127.0.0.1:5000` (loopback-only); if the proxy is on another host, opt in with `ASPNETCORE_URLS=http://0.0.0.0:5000` and restrict the firewall rule to the proxy host.

### Windows Firewall

Open inbound TCP 5000 only from the reverse-proxy host's IP:

```powershell
New-NetFirewallRule `
    -DisplayName "ArcGIS MCP Server (proxy inbound)" `
    -Direction Inbound -Action Allow `
    -Protocol TCP -LocalPort 5000 `
    -RemoteAddress <proxy-host-ip> `
    -Profile Any
```

Defense in depth: the `-RemoteAddress` constraint silently drops packets from any other source. Only your reverse-proxy host can reach the MCP listener.

### nginx (SWAG) example

```nginx
server {
    listen 443 ssl;
    server_name arcgis-mcp.example.com;
    include /config/nginx/ssl.conf;

    # MCP Streamable HTTP can promote any POST response into a long-lived SSE
    # stream for server-to-client push. Buffering off + generous timeout are
    # both required — without them, the connection appears frozen until tool
    # calls complete, breaking the client's expectation of incremental responses.
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    client_max_body_size 0;

    location / {
        include /config/nginx/proxy.conf;
        proxy_pass http://<pro-machine-lan-ip>:5000;
    }
}
```

`proxy_buffering off` is mandatory, not optional — Streamable HTTP responses can stay open for the duration of a tool call.

### Copilot Studio wizard

In Copilot Studio: **agent → Tools → Add a tool → Model Context Protocol** (the onboarding wizard, *not* the Power Apps custom connector path):

- **Server URL**: `https://your-subdomain.example.com/mcp`
- **Authentication**: API key
  - **Type**: Header
  - **Header name**: `X-Api-Key`
  - **Value**: paste the token you generated above

The wizard verifies the connection by issuing a real `initialize` handshake against your endpoint. If it succeeds you'll see your tool list populate. **Generative orchestration must be enabled on the agent** — classic dialog flows can't call MCP tools.

### Smoke test

From any machine with the token:

```bash
curl --max-time 15 -X POST https://your-subdomain.example.com/mcp \
  -H "X-Api-Key: <token>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"smoketest","version":"0.0.1"}}}'
```

Expected: HTTP 200, SSE body containing `"serverInfo":{"name":"ArcGisMcpServer"...}`. Verify auth is enforced by sending the same request without the `X-Api-Key` header — expect 401.

---

## Logging

The Add-In writes `mcp-bridge.log` to `Project.Current.HomeFolderPath`, falling back to `%TEMP%` if no project is open. Two entry types:

- **Thrown exceptions** — full stack trace via `LogException`.
- **Non-success responses** — `RESPONSE_NOT_OK error=<message>` entries via `LogNonSuccess`. Captures structured failures (`{success:false}` returns) that aren't exceptions, so handlers like `export_layout` and `count_features` leave an audit trail when they reject input.

Best-effort — logging never breaks the IPC loop.

---

## Troubleshooting

### "An error occurred invoking 'X'" generic errors after a Pro restart
Pre-`G7` this happened because the MCP server cached the original pipe name. As of [`27672f8`](https://github.com/lucasmcoleman/MCP-Server-ArcGIS-Pro-AddIn/commit/27672f8), it re-discovers per request — so this should self-heal on the next call. If it doesn't:
1. Check `%LOCALAPPDATA%\ArcGisMcpBridge\` — there should be exactly one `<PID>.json` whose PID matches your live Pro.
2. Check the bridge log: `<aprx-folder>\mcp-bridge.log`.

### Add-In change didn't take effect after rebuild
Pro caches the extracted DLL in `%LOCALAPPDATA%\ESRI\ArcGISPro\AssemblyCache\{c56ccfd4-…}\`. The `restart-dev-cycle.ps1` script wipes this for you. If you run a manual deploy, also delete that folder before relaunching Pro.

### `'RegisterAddIn.exe' is not recognized` during MSBuild
Benign. The `.esriAddinX` bundle is built before that step; just do the file copy manually to the AddIns folder.

### Bypass the MCP server entirely (raw pipe debugging)

Useful when MCP-routed calls fail mysteriously and you want to confirm the Add-In is healthy:

```powershell
$p = New-Object System.IO.Pipes.NamedPipeClientStream(".", "ArcGisProBridge_<PID>", [System.IO.Pipes.PipeDirection]::InOut)
$p.Connect(3000)
$r = New-Object System.IO.StreamReader($p)
$w = New-Object System.IO.StreamWriter($p); $w.AutoFlush = $true
$w.WriteLine('{"op":"pro.getActiveMapName","args":null}')
$r.ReadLine()
```

Replace `<PID>` with the live Pro PID from `tasklist` or the registry JSON.

---

## Container image (optional)

```bash
docker build -f McpServer/ArcGisMcpServer/Dockerfile -t arcgis-mcp-server .
docker run --rm -i \
  -e ARCGIS_MCP_PIPE_NAME=ArcGisProBridgePipe \
  arcgis-mcp-server
```

> **IPC limitation:** Named pipes don't traverse container ↔ host boundaries on Linux. The image is intended for packaging/distribution and Windows-container hosts that share the host's pipe namespace. For local dev on the same Windows machine as Pro, the published exe (via `build-mcp-server.ps1`) is simpler.

---

## Project structure

```
MCP-Server-ArcGIS-Pro-AddIn/
├── AddIn/
│   └── APBridgeAddIn/                 # ArcGIS Pro Add-In (in-process)
│       ├── Config.daml                # Add-In manifest (GUID, version, autoLoad)
│       ├── Module1.cs                 # Module init/uninit + project event subscriptions
│       ├── Button1.cs                 # Optional UI button (start/stop bridge)
│       ├── ProBridgeService.cs        # Concurrent named-pipe server + dispatcher + core handlers
│       ├── ProBridgeService.View.cs   # capture_map_view, camera, bookmarks
│       ├── ProBridgeService.Editing.cs    # update/delete features, polylines, edit session
│       ├── ProBridgeService.MapAdmin.cs   # create map, basemap, def query, labeling
│       ├── ProBridgeService.Layout.cs     # legend, north arrow, scale bar, text, frame extent
│       ├── ProBridgeService.Symbology.cs  # renderers (simple/unique/graduated)
│       ├── ProBridgeService.Catalog.cs    # GDB contents, dataset describe
│       ├── ProBridgeService.Analysis.cs   # field statistics, select-by-location
│       ├── ProBridgeService.Python.cs     # execute_python (CalculateValue channel + warm-up gate)
│       ├── ProBridgeService.GpCatalog.cs  # describe/search GP tools
│       ├── BridgeRegistry.cs          # Per-PID registry write/update/cleanup
│       ├── IpcModels.cs               # IpcRequest / IpcResponse records
│       ├── ModelBuilder/
│       │   ├── AtbxManager.cs         # Model JSON ↔ .atbx ZIP marshalling
│       │   ├── GpToolCatalog.cs       # Hand-pinned signatures (win over dynamic)
│       │   └── SystemToolboxCatalog.cs# Runtime schemas from Pro's installed toolboxes
│       └── APBridgeAddIn.csproj       # MSBuild project (Pro SDK targets)
│
├── McpServer/
│   └── ArcGisMcpServer/               # MCP server (.NET 8 console)
│       ├── Program.cs                 # Host bootstrap, BridgeClient DI
│       ├── Tools/
│       │   └── ProTools.cs            # [McpServerTool] methods (one per op)
│       ├── Ipc/
│       │   ├── BridgeClient.cs        # Named-pipe client w/ retry, timeout, rediscovery
│       │   ├── BridgeDiscovery.cs     # Reads %LOCALAPPDATA%\ArcGisMcpBridge\
│       │   └── IpcModels.cs           # Mirror of Add-In DTOs
│       ├── Dockerfile
│       └── ArcGisMcpServer.csproj
│
├── tools/
│   ├── Invoke-BridgeOp.ps1            # Direct named-pipe client (debug without MCP)
│   └── Test-BridgeLive.ps1            # 41-check live smoke battery (run with Pro open)
├── tests/
│   └── AtbxTests/                     # Out-of-process .atbx round-trip suite (no Pro needed)
├── .mcp.json                          # MCP manifest (points at published exe)
├── build-mcp-server.ps1               # Single-file publish helper
├── restart-dev-cycle.ps1              # Wipe AssemblyCache + rebuild MCP in one shot
├── README.md                          # This file
├── CHANGELOG.md                       # Round 1/2/3 evolution
└── MCPServer_ArcGISAddIn.gif          # Demo
```

---

## Extending — patterns to follow

When adding a new handler, follow the established idioms (every one of these is a verified pattern from the Round 1/2/3 work):

| Situation | Pattern |
|---|---|
| Project-lifecycle ops (Create/Open project) | Wrap body in `await System.Windows.Application.Current.Dispatcher.InvokeAsync(...)` and unwrap the nested `Task` returned. `QueuedTask.Run` alone is **not** enough — `Project.CreateAsync`/`OpenAsync` need the WPF GUI thread. |
| GUI-thread pane creation (open layout, etc.) | Lookup work inside `QueuedTask.Run`; pane creation via `FrameworkApplication.Current.Dispatcher.InvokeAsync` |
| Resource not found (layer, layout, map) | `throw new InvalidOperationException($"Layer not found: {name}")` inside QueuedTask. The outer `RunAsync` catch logs it and returns a structured error. |
| GP tool error messages | Build defensively: `result.Messages.Any() ? join(...) : "fallback message including tool name"` to avoid empty `"GP tool failed: "` strings. |
| Silent-success detection | After the SDK call, post-check (e.g., `File.Exists`, `projectName match`) and return `{success:false}` if the post-check fails. The SDK can lie. |
| Value-table GP params | Use `FlattenGpParam(JsonNode)` — handles two-level `JsonArray` as arcpy `"tok tok;tok tok"` strings. |
| MCP tool wrapper (`ProTools.cs`) | Always `Task<string>` returning `FormatResult(r, "pro.X")`. Never `throw new Exception(r.Error)` — the MCP SDK swallows thrown messages, leaving only generic errors. |
| Geographic extent handling | If `sr.IsGeographic` and any bound exceeds ±180/±90, clamp before returning. Pro doesn't clamp `MapView.Extent` to SR domain. |
| NaN/Infinity in responses | The bridge's `SendAsync` already uses `JsonNumberHandling.AllowNamedFloatingPointLiterals` — no extra work needed for Pro SDK doubles like `Camera.Pitch`. |

See `CHANGELOG.md` for the historical context (which fix introduced which pattern).

---

## License

MIT License — see [LICENSE](LICENSE) for the full text. This applies to this repository's original work.

This project originated as a fork of [nicogis/MCP-Server-ArcGIS-Pro-AddIn](https://github.com/nicogis/MCP-Server-ArcGIS-Pro-AddIn), which carries no license; any surviving upstream-derived fragments remain their original author's. In practice the codebase has been almost entirely rewritten since the fork — of the files that still exist from the last upstream merge, only one small file is byte-identical to upstream, while the core logic files have grown roughly 10-25x with near-total insertions over the original content.

---

## Acknowledgments

- The MCP SDK and protocol from [Model Context Protocol](https://modelcontextprotocol.io)
- Esri's ArcGIS Pro SDK for .NET
- The Round 1/2/3 hardening work — see `CHANGELOG.md`
