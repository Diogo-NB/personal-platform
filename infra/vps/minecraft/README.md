# Minecraft (Fabric) on the VPS

A Fabric server for Minecraft Java 26.3 at `mine.diogo-nb.com.br`, port
`25565/TCP`, in the Dokploy project `personal`.

The image is `itzg/minecraft-server` pinned to a release tag, with Java 25,
which Minecraft 26.3 requires. On every start it installs Fabric Loader
`0.20.1` (installer `1.1.2`) and downloads the mods listed in
`MODRINTH_PROJECTS`, each pinned by its Modrinth version ID:

| Mod | Version | Purpose |
|---|---|---|
| [Fabric API](https://modrinth.com/mod/fabric-api) | 0.167.0+26.3 (beta) | Library that most Fabric mods require |
| [Lithium](https://modrinth.com/mod/lithium) | 0.26.4 | Faster game logic: ticking, mob AI, collisions |
| [FerriteCore](https://modrinth.com/mod/ferrite-core) | 9.0.0 | Lower memory use |
| [Krypton](https://modrinth.com/mod/krypton) | 0.3.2 | Faster networking |
| [JEI](https://modrinth.com/mod/jei) | 31.23.0.130 (beta) | Since Minecraft 1.21.2 recipes live on the server, so JEI must run there to send them to players' JEI |
| [MezzConfig](https://modrinth.com/mod/mezzconfig) | 0.7.1 (beta) | Configuration library that JEI requires |
| [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap) | 26.6.2 | Detects each world, so waypoints stay separate per dimension and world, and adds server-side settings for what the minimap may show |
| [Chunky](https://modrinth.com/mod/chunky) | 1.5.66 | Generates terrain ahead of time, so players do not wait for it |
| [spark](https://modrinth.com/mod/spark) | 1.10.187 | Profiler: heap, GC pauses, tick times and CPU use |
| [ServerCore](https://modrinth.com/mod/servercore) | 1.5.21 | Server optimizations: lower tick rate for entities far from players, item and XP merging, mob and breeding caps |
| [Debugify](https://modrinth.com/mod/debugify) | 26.3.0.0 | Fixes for known vanilla bugs, some of them performance bugs |
| [Cloth Config](https://modrinth.com/mod/cloth-config) | 26.3.161 | Configuration library that AutoTools requires |
| [FallingTree](https://modrinth.com/mod/fallingtree) | 26.3.0.5 | Cutting one log fells the whole tree. Server-side, works with vanilla clients |
| [AutoTools](https://modrinth.com/mod/minecraft_autotools) | 3.4.3 | Switches to the best tool in the inventory for the block or mob. Needed on both server and client |
| [ReTerraForged](https://github.com/Vladeezyy/reterraforged) (Vladeezyy's fork, LGPL-3.0) | 0.0.34 | TerraForged-style terrain: continents, mountain ranges, river networks, erosion |

ReTerraForged is not on Modrinth. `MODS` downloads its jar from the GitHub
release `v0.0.34-26.3`, and `DATAPACKS` downloads the release's preset datapack
into `world/datapacks/`. The jar's SHA-256 is
`9cc2b20ff845d322213e295d6176dba7842e18a608e484f0716d8e3c596ee178`, the same as
the copy in the client modpack. Release assets are not checksummed by the
image, so compare that hash after an update
(`sha256sum /data/mods/reterraforged-*.jar` in the container).

None of the Modrinth mods is required on the client, so players can join with an unmodded
26.3 client. JEI, Xaero's Minimap and AutoTools only do something for players
who also install them.

Client-only mods do not go on the server. They are installed by each player:

| Mod | Fabric 26.3 build |
|---|---|
| [Sodium](https://modrinth.com/mod/sodium) | 0.9.4-beta.2 |
| [Iris](https://modrinth.com/mod/iris) | 1.11.7 (shaders; needs Sodium) |
| [Continuity](https://modrinth.com/mod/continuity) | 3.0.1 |
| [BetterF3](https://modrinth.com/mod/betterf3) | 20.0.0, which requires [Cloth Config](https://modrinth.com/mod/cloth-config) |
| [MezzConfigGUI](https://modrinth.com/mod/mezzconfiggui) | 0.6.6 (optional settings screen for JEI) |
| JEI, MezzConfig, Xaero's Minimap, ReTerraForged, AutoTools, Cloth Config | Same versions as the server |

## Access

The server runs in **online mode** with an enforced **whitelist**:

- **Online mode** makes Mojang verify each player's Microsoft account on join,
  so nobody can play under someone else's name. Skins load normally.
- **The whitelist** admits only the accounts added to it. `ENFORCE_WHITELIST`
  also kicks a player who is online when they are removed.

Manage the whitelist from the container's terminal, or on the VPS with
`docker exec -i <container>` before each command:

```sh
rcon-cli whitelist add <player>
rcon-cli whitelist remove <player>
rcon-cli whitelist list
rcon-cli op <player>
```

The lists are saved in `whitelist.json` and `ops.json` in the data volume and
survive redeploys. An empty whitelist turns everyone away, including you, so
add players right after the first deploy. RCON listens only inside the
container, with a password the image generates; never publish port `25575`.

A login mod such as AuthMe or EasyAuth adds nothing in online mode, because
Mojang already verifies the account. Online mode and the whitelist do not
protect against:

- **A whitelisted player griefing, or a mod corrupting the world.** Volume
  backups are the only remedy; see [Storage and backups](#storage-and-backups).
- **Traffic floods.** Nothing in the game stops them; they depend on
  Hostinger's network. The address is not advertised, which keeps the risk low.
- **Operators.** Op only people you trust: operators can change the
  whitelist, gamemode and world.

### Switching from offline mode

Player data is keyed by UUID. The first test deployment ran in offline mode,
where UUIDs are derived from the username; online mode uses the account's real
UUID. Players who joined during that test start again with an empty inventory
at spawn, and entries in `ops.json` or `whitelist.json` from that time do not
match. Add players again with the commands above. The world is unchanged.

## Deployment

1. **DNS.** `mine` is in `vpsServiceNames`. The operator reviews and deploys
   only the DNS stack:

   ```sh
   cd infra/aws
   cdk diff PersonalPlatformDnsStack
   cdk deploy PersonalPlatformDnsStack
   dig A mine.diogo-nb.com.br +short
   ```

   The diff must add exactly one alias record, `mine.diogo-nb.com.br`. Players
   connect to `mine.diogo-nb.com.br` without a port, since `25565` is the
   default. No SRV record is needed.
2. **EULA.** `EULA: 'TRUE'` in Compose accepts the
   [Minecraft EULA](https://aka.ms/MinecraftEULA). Read it before the first
   deployment.
3. **Dokploy service.** Create a **Compose** service named `minecraft` in
   `personal` / `production`. Use this repository as its Git source and
   `infra/vps/minecraft/compose.yaml` as its Compose path. Select Compose
   mode, not Swarm Stack. Leave Domains empty, since the game protocol is not
   HTTP and Traefik does not route it. Keep the published port and keep
   automatic deployments off, so a push never restarts the server while
   people are playing. No environment variables are needed.
4. **Deploy and watch the logs.** The first start downloads Fabric, the
   Mojang server and the mods, then generates the world. It is ready when the
   logs show `Done (…)! For help, type "help"`. The log lists every loaded
   mod under `Loading N mods`.
5. **Firewall.** First check the port is free: `ss -tlnp | grep 25565` on the
   VPS should print only Docker's listener for this container. Then allow
   inbound `25565/TCP` in Hostinger's panel firewall. Do not open RCON
   (`25575`) or query ports.
6. **Whitelist.** Add yourself and the other players, and op yourself, from
   the container's terminal (see [Access](#access)):

   ```sh
   rcon-cli whitelist add <player>
   rcon-cli op <player>
   ```

7. **Connect** to `mine.diogo-nb.com.br` from Minecraft Java 26.3.

## Resources

The VPS has 2 vCPU and 7.8 GiB of RAM shared with every other service.

| Setting | Value | Reason |
|---|---|---|
| Container memory | 4.5 GiB | Fits what the other services leave: 5,092 MiB was available with Minecraft stopped on 2026-11-28, so this leaves about 480 MiB, or about 230 MiB with InvestFlow's MCP server at its 256 MB limit. 5 GiB or more would push the other services into swap |
| Heap | 3.5 GiB, fixed (`-Xms` = `-Xmx`, pre-touched) | The whole heap is resident from startup, so the footprint is known at deploy time instead of growing later. Memory outside the heap was about 0.5 GiB at idle in local tests, leaving room for more under load |
| Swap | None (`memswap_limit` = memory limit) | A swapped-out JVM heap makes garbage collection stall and loads the disk the other services use |
| OOM priority | `oom_score_adj: 500` | If the host runs out of memory, the kernel kills Minecraft before PostgreSQL, Keycloak or the apps |
| CPU | 1.5 cores | Keeps half a core for the other services when the server is busy |
| View / simulation distance | 10 / 8 chunks | Chunk loading and ticking are the main CPU cost |
| Maximum players | 10 | Within what two vCPUs can run |

If the container reaches its limit, Docker restarts only Minecraft; check for OOM restarts in Dokploy or Beszel. Dokploy's own server has no memory limit and used about 1 GB after 28 days of uptime. If the other services' use grows past about 3.25 GiB, lower `MEMORY` and the limit together.

Generating new terrain is the heaviest load. Watch tick times with
`rcon-cli tick query`; values that stay above 50 ms mean the server is lagging. If it lags,
lower the view distance first. Watch for Hostinger CPU throttling under
sustained load; the CPU-credit question in `docs/vps-platform.md` is still
open.

## Measuring memory

The heap is fixed and pre-touched, so container memory always shows it in
full; it does not show how much of it the game needs. Two sources do:

- **GC log**, `/data/gc.log`, rotated at 10 MiB across five files
  (`JVM_OPTS` in Compose). It lives in `/data` rather than `/data/logs`
  because the JVM opens it before Minecraft creates `logs/`, and on a fresh
  volume a missing directory stops the JVM from starting. Each garbage collection writes one line, for
  example `Pause Young (Normal) (G1 Evacuation Pause) 2950M->1180M(3584M) 12.4ms`:
  the heap before, the heap still in use after, the heap size, and the pause.
  The highest "after" value during a busy session is what the game holds.
- **spark**, from the container's terminal:

  ```sh
  rcon-cli spark health      # heap, tick times, CPU, GC now
  rcon-cli spark gc          # collections since startup: count, durations
  rcon-cli spark profiler start --timeout 300   # 5-minute CPU profile, then a report link
  ```

  Profiler and heap reports are uploaded to spark's viewer site to be read.

To summarise the GC log after a session:

```sh
grep -h 'Pause' /data/gc.log* | grep -oE '[0-9]+M->[0-9]+M\([0-9]+M\) [0-9.]+ms' \
  | awk -F'[->M()ms ]+' '{ if ($2>a) a=$2; if ($4>p) p=$4; n++ } END { print n" pauses, max heap after GC "a" MiB, longest pause "p" ms" }'
```

Size the heap at about 1.5 to 2 times the largest "after" value, and keep
about 0.5 GiB between the heap and the container limit: memory outside the
heap measured about 400 MiB under Chunky load on 2026-11-29. On that day, with
Chunky running, the other containers used 1,948 MiB (3,168 MiB at their
separate peaks, Dokploy the largest at 1,357), the host had 1,530 MiB
available, memory pressure was zero, and no process had been OOM-killed.

## ServerCore

ServerCore's settings are in `/data/config/servercore/`, created on first
start. Its **dynamic** section can lower view distance, simulation distance,
chunk-tick distance and mob caps when ticks average above `target-mspt` (35 by
default), and raise them again afterwards. It is off by default, so
`VIEW_DISTANCE` and `SIMULATION_DISTANCE` from Compose apply. When it is on,
the values listed under `dynamic` override `server.properties`; set their
maximums to 10 and 8 to match. Its entity activation range, item and XP
merging and caps are on by default. Restart the server after editing.

## World generation

ReTerraForged only shapes a world created with its preset. The datapack must be
in `world/datapacks/` before the world's first start, which `DATAPACKS` does.
An existing world keeps its terrain; for ReTerraForged terrain on a world
created without it, start a new world (`LEVEL` or delete the world folder). On
startup the log shows `[RTF world] ReTerraForged 0.0.34`, and
`rcon-cli datapack list` lists `file/reterraforged-preset-26.3.zip`. Run
`rcon-cli reterraforged info` for the world's generation details.

Updating ReTerraForged can change terrain for new chunks, so already
generated and newly generated areas may not line up. Pin it and update rarely,
after reading its release notes.

Pre-generate the area around spawn before players join, so that exploring
does not generate terrain under load:

```sh
rcon-cli chunky radius 2000
rcon-cli chunky start
rcon-cli chunky progress
```

Measured locally on 2026-11-28 with the 1.5-CPU limit: about 60–70 chunks a
second with ReTerraForged's Default preset, the CPU limit fully used, and
memory steady at 3.8 GiB of 4.5. A 512-block radius (4,225 chunks) took 82
seconds, and 84 seconds with view distance 10 and a 5 GiB limit; a 2,000-block radius (about 62,500 chunks) would take about 15–20
minutes at that rate, and longer if the VPS is slower. Generating competes with
the other services for CPU only up to the 1.5-core limit. Run it when nobody
is playing, and check disk use afterwards.

## Storage and backups

The world, configuration, mods and logs live in the named volume
`minecraft-data`, mounted at `/data`. Dokploy prefixes it with the Compose
project name. Never run `docker compose down -v`, and never run two
containers against the volume.

Compose environment variables overwrite `server.properties` on every start.
Change settings in `compose.yaml`, not in the file inside the volume. Mod
configuration is in `/data/config` and stays in the volume.

Use Dokploy **Volume Backups** for the volume, with **Turn off Container**
enabled so the world files are consistent, and prefix `minecraft/`. The
TeamSpeak runbook's backup section describes the S3 destination and
retention; use the same approach. Test a restore into a new volume before
relying on the backups.

## Mods

Add a mod as a line in `MODRINTH_PROJECTS`, in the form
`<project slug>:<version ID>`. Find the version ID on the mod's Modrinth
versions page, or with the API:

```sh
curl -s 'https://api.modrinth.com/v2/project/<slug>/version?loaders=["fabric"]&game_versions=["26.3"]'
```

`MODRINTH_DOWNLOAD_DEPENDENCIES` is `none`, so list each required dependency
yourself, also pinned; the API response names them under `dependencies`.
Before adding a mod, check on Modrinth whether it is needed on the server,
the client, or both:

- **Server-side only** (performance, admin, world tools): players need
  nothing.
- **Required on both** (new blocks, items, mobs, dimensions): every player
  must install Fabric Loader and the same mod versions, or they cannot join.

Removing a mod that added blocks or items deletes them from the world. Back up
before removing one.

## Updates

1. Read the release notes of the mods and Fabric Loader. Minecraft does not
   support downgrades: a world opened by a newer version cannot be opened by
   an older one. Every mod must have a build for the new Minecraft version.
2. Tell the players, then run a manual volume backup with the container
   stopped.
3. Change `VERSION`, `FABRIC_LOADER_VERSION` and every mod's version ID
   together, and the image tag if a new Java version is needed. Validate:

   ```sh
   docker compose -f infra/vps/minecraft/compose.yaml config --quiet
   ```

4. Commit through the normal review workflow, deploy the revision manually in
   Dokploy, and check the logs, a test login and memory use.

## References

- [itzg/minecraft-server documentation](https://docker-minecraft-server.readthedocs.io/)
- [Fabric documentation](https://docs.fabricmc.net/)
- [Modrinth API](https://docs.modrinth.com/api/)
