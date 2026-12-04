---
name: cities-skylines-autonomous-builder
description: "Operate a running Cities: Skylines 1 city through the Skylines Agent Bridge localhost API — read real city state (problems, facilities, networks, zoning, economy), then plan, build roads, zone land, place/move buildings, bulldoze, adjust tax and simulation speed, and save with verification. Use for autonomous CS1 city building, expansion, road/zone repair, traffic and service diagnostics, or taking over an existing save. Never uses screenshots, OCR or mouse simulation for in-game construction."
---

# Cities: Skylines 1 Autonomous Builder

Control a live Cities: Skylines 1 city through a local HTTP bridge. All in-game construction
happens through the API, never through screen capture or mouse clicks.

Bridge: `http://127.0.0.1:32123` (loopback only, started by the `Skylines Agent Bridge` mod).

Deployment root: `D:\AI-Gaming\CitiesSkylines-Agent`. Helper scripts live in its `scripts/` folder.

## Absolute Rules

1. **State before action.** Always read state before changing anything, and re-read after.
   A `{"ok":true}` response is *not* proof the world changed. Re-query and compare.
2. **Never trust a failed call to have done nothing.** CS1 can partially apply an operation and
   still return an error (observed: a road segment is created, then naming throws). After any
   error, re-read state before retrying, or you will create duplicates.
3. **The simulation must be actively running for write commands.** A paused city rejects writes,
   but unpausing alone is not enough — issuing a write immediately after unpausing can still fail
   with `InvalidOperationException: Already in the same thread. Call directly`. Use
   `Wait-CsSimulationRunning` (polls until `paused=false` **and** `finalSpeed>0`), or unpause and
   wait ~2 s before the first write.
3b. **Verify construction with `/state/networks`, never with `summary.network.segments`.**
   The summary counter counts *all* net services (roads + public transport + beautification) and was
   observed to lag behind reality after a partially-applied command. `Get-CsRoadTotal` is the
   authoritative road count.
4. **Back up before anything destructive**, and never overwrite the user's original saves.
   Save under a new name; keep the original `.crp` untouched.
5. **Small batches.** Inspect → plan → one small batch → let the sim settle → re-read → verify.
   Never fire dozens of unverified mutations.
6. **No fake capabilities.** If an endpoint doesn't exist or has no effect, say so and record it
   in `UNSUPPORTED-FEATURES.md`. Do not claim public-transport lines, terrain editing, or
   tree planting unless a real endpoint performs them.
7. **Bounded retries.** Retry a failed command at most twice with adjusted parameters, then stop,
   log, and report. Never loop indefinitely.

## Startup Sequence

```powershell
cd D:\AI-Gaming\CitiesSkylines-Agent
. .\scripts\cs-api.ps1

# 1. Is the bridge alive and is a level loaded?
$h = Test-CsHealth
if (-not $h -or -not $h.levelLoaded) { .\scripts\Start-City-Agent-Resume.ps1 }

# 2. Baseline state
Invoke-CsApi GET /state/summary
Invoke-CsApi GET /state/problems
Invoke-CsApi GET /state/demand
Invoke-CsApi GET /state/zones
Invoke-CsApi GET /state/economy
```

`/health` returns `{"ok":true,"mod":"Skylines Agent Bridge","levelLoaded":true,"port":32123}`.
`levelLoaded:false` means the mod is active but no city is loaded — load a save first.

## Verified API Surface

Read (all verified working against CS1 1.17.1-f4):

| Endpoint | Returns |
| --- | --- |
| `GET /health` | mod presence + level loaded flag |
| `GET /state/summary` | game time, build index, paused/speed, node/segment/lane counts, citizen count, RCI demand |
| `GET /state/problems` | problem notifications with counts (`RoadNotConnected`, `TaxesTooHigh`, ...) |
| `GET /state/demand` | residential / commercial / workplace demand 0-100 |
| `GET /state/chirps` | citizen chirps (social feed) |
| `GET /state/zones` | zone block count, total cells, zoned cells, per-zone areas |
| `GET /state/economy` | tax rates (per service/sub-service/level + aggregate), budget info |
| `GET /state/facilities` | placed service buildings (`?service=Water&includeMapObjects=true`) |
| `GET /state/growables` | zoned growable buildings |
| `GET /state/networks` | net segments — **array key is `segments`** (`?service=Road&limit=N`) |
| `GET /state/road-anomalies` | disconnected/near-miss/short segments |
| `GET /state/external-connections` | outside connections + local road components |
| `GET /state/building-anomalies` | buildings overlapping roads |
| `GET /state/zone-anomalies` | mottled / hole-y zone clusters |
| `GET /state/saves` | saves directory + save list |
| `GET /prefabs/roads` | road prefab names (use `name`, e.g. `Basic Road`) |
| `GET /prefabs/networks` | all net prefabs by service |
| `GET /prefabs/buildings` | all building prefabs (3319 on this install) with service + footprint |

Write (all verified to actually change the world):

| Endpoint | Body | Notes |
| --- | --- | --- |
| `POST /commands/build-network` | `roadPrefab, start{x,z}, end{x,z}, name?, dryRun?` | returns `segmentId`, `startNodeId`, `endNodeId` |
| `POST /commands/build-road` | same | compatibility alias |
| `POST /commands/set-zone` | `zone, center{x,z}, radius, preserveOccupied?, dryRun?` | radius max 256 |
| `POST /commands/place-building` | `buildingPrefab, position{x,z}, angleDegrees?, dryRun?` | returns `buildingId` |
| `POST /commands/move-building` | `id, position{x,z}, angleDegrees?, dryRun?` | **delete + recreate: the ID changes** |
| `POST /commands/bulldoze` | `entityType: netSegment\|netNode\|building, id, keepNodes?, dryRun?` | |
| `POST /commands/save` | `name` | async; poll `/state/saves` / disk |
| `POST /commands/set-simulation-speed` | `paused?, speed?` | speed 1-3 |
| `POST /commands/set-tax-rate` | `service, rate, subService?, dryRun?` | rate 1-29 |
| `POST /commands/batch` | `commands:[{type:'build-road'\|'set-zone', ...}], dryRun?, stopOnError?` | max 32; **only those two types** |
| `POST /commands/set-building-active` | `id, active` | flags gain/lose `Active` |
| `POST /commands/disable-blocked-assets` | `dryRun?` | assets missing from workshop |
| `POST /commands/repair-zones-to-growables` | `dryRun?` | snap zones to existing growables |
| `POST /commands/repair-zone-clusters` | `preferGrowableZone?, dryRun?, ...` | fix mottled clusters |

`dryRun` is supported by every mutating command. **Always dry-run first when the city is not a
throwaway test save.**

## Hard-Won Gotchas

- **`/state/networks` uses `segments`, not `networks`.** Reading `.networks` silently yields null.
- **`set-zone` radius too small = silent no-op.** It matches `ZoneBlock.m_position` within `radius`;
  block centres sit ~30-60 m off the road centreline. `radius:30` returned `matchingBlocks:0` while
  `radius:60` matched both blocks. If `changedCells` is 0, widen the radius and dry-run again.
- **Zone blocks only exist next to roads.** An empty map with no player roads has
  `zoneBlockCount: 0`, so zoning cannot do anything until a road is built.
- **`move-building` returns a new `buildingId`.** Always use the new ID afterwards;
  the old ID then answers `Building was not found`.
- **Road `name` handling can throw after the segment already exists.** Verify by segment count.
- **Newly built roads immediately generate zone blocks**, so the correct order is
  road → read `/state/zones` → zone → read `/state/zones` again.
- **`/commands/save` is asynchronous** (`isSaving:true`). Poll until the `.crp` exists on disk
  before claiming the save succeeded.
- **Large cities can exhaust RAM.** A 196k-citizen city on a 16 GB machine crashed CS1 with
  `ColossalNative.dll` access violation at 96% memory. Prefer a test city for heavy work, and
  treat a crash as out-of-memory, not a bug in the bridge.

## The Seven Specialist Roles

Work as one agent wearing these hats. Each role states what to read and what to do.

### 1. City Master Planner
Read `/state/summary`, `/state/demand`, `/state/zones`, `/state/economy`.
Decide overall layout: where the next district goes, which road hierarchy serves it, how growth
stages sequence (services before density). Keep a road hierarchy: highway → arterial → collector
→ local. Never zone land that no road reaches.

### 2. Road Engineer
Read `/state/networks?service=Road&limit=5000`, `/state/road-anomalies`,
`/state/external-connections`.
Build main arterials first, then collectors, then local streets. Connect to the existing network —
`build-network` reuses a node within 2 m, so pass endpoints that coincide with existing node
positions to get real intersections. Repair with `bulldoze` + rebuild rather than hoping a
crossing became a junction (CS1 crossings are not intersections without a shared node).

### 3. Zoning Engineer
Read `/state/zones` and `/state/growables` before and after.
Paint low density residential/commercial/industrial first; keep `preserveOccupied:true` unless the
user explicitly wants developed blocks repainted. High density only where demand and services
support it.

### 4. Public Facilities Engineer
Read `/state/facilities`, `/state/problems`.
Place water, power, garbage, healthcare, fire, police, education in that order of urgency, each
within reach of the district it serves. Verify each placement through `/state/facilities`.

### 5. Traffic Engineer
Read `/state/road-anomalies`, `/state/networks`, `/state/problems`.
Diagnose with anomaly endpoints and network topology — **not** screenshots. Widen or re-route
arterials, remove near-miss stubs, rebuild short segments. Bus/metro/train **line editing is not
supported by this bridge** — report it as a gap instead of pretending.

### 6. Economy Advisor
Read `/state/economy`, `/state/problems`, `/state/summary`.
Balance the budget with services and growth first. Raise taxes only when
`/state/problems` shows no `TaxesTooHigh` and the treasury needs it; lower them when it does.
Never raise taxes purely for cash. `set-tax-rate` returns before/after per scope — read it.

### 7. Maintenance Engineer
Read `/state/problems`, `/state/building-anomalies`, `/state/zone-anomalies`,
`/state/road-anomalies`.
Repair what is provably broken: bulldoze abandoned/overlapping buildings, reconnect roads,
`repair-zone-clusters` for mottled zoning, `disable-blocked-assets` for missing workshop assets.

## Mode A — Build a City From Scratch

1. Read map facts: `/state/summary`, `/state/networks`, `/state/external-connections`.
   **There is no terrain-elevation endpoint** — do not invent elevation data. Use existing network
   positions as proof of buildable land.
2. Write a short plan: districts, road hierarchy, service order, growth stages.
3. Pick a development centre next to an existing connection (highway/outside road).
4. Build the arterial spine, verifying segment counts after each batch.
5. Read `/state/zones` — zone blocks now exist. Paint residential, then commercial, then industrial.
6. Place water and power, then garbage, then services.
7. Set a sane tax rate (9-12% is a safe band) and start the simulation.
8. Observe `/state/summary` and `/state/demand`; expand when demand is high and services keep up.
9. Verify everything, then save under a new name.

## Mode B — Take Over an Existing City

1. Always back up the save first (`.\scripts\backup-city.ps1`).
2. Read summary, problems, economy, networks, facilities, anomalies.
3. Diagnose before touching anything. Produce a short prioritized fix list.
4. **Preserve first.** Do not bulldoze mature districts. Only rebuild what is provably broken.
5. Apply fixes in small batches, re-reading state after each.
6. Save to a **new** save name so the original remains recoverable.
7. Restore the original tax rates and simulation state you changed.

## Mode C — Continuous Operations

For requests like "expand the industrial zone", "fix the roads", "add schools", "check finances":
read only the state relevant to that request, act in small verified batches, re-read, save.
Never re-plan the whole city for a local request.

## Verify-Then-Save Loop

```powershell
# mutate
Invoke-CsApi POST /commands/build-network @{ roadPrefab='Basic Road'; start=@{x=200;z=200}; end=@{x=260;z=200}; name='Agent Link' }

# verify  (road count from /state/networks, NOT the summary counter)
Get-CsRoadTotal                                                   # expect +1
Get-CsRoadSegmentNear -X 200 -Z 200 -ToleranceMeters 15

# or let the helper do build + verify + retry for you
$r = Invoke-CsBuildRoadVerified -Start @{x=200;z=200} -End @{x=260;z=200} -Name 'Agent Link'
$r.ok; $r.segmentId; $r.before; $r.after

# save under a new name, then confirm the file exists
Invoke-CsApi POST /commands/save @{ name='AgentCity-01' }
.\scripts\verify-save.ps1 -Name 'AgentCity-01'
```

## Reporting

After a work session, report: what was read, what was planned, what was changed (with IDs),
what was verified and how, what failed, and what remains unsupported. Distinguish
**verified / partially verified / unverified / unsupported** explicitly.
