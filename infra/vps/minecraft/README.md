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

All four are server-side only, so players join with an unmodded 26.3 client.

## Access

The server runs in **offline mode** with no whitelist, ban list or password.
Minecraft has no built-in join password; adding one needs a mod such as
EasyAuth, which this first deployment leaves out. Anyone who knows the address
can join, under any username, without a Microsoft account.

Because any username can be claimed by anyone:

- **Make nobody an operator.** Someone joining under an operator's name gets
  that operator's powers. Run admin commands from the server console instead:

  ```sh
  docker exec -i <container> rcon-cli <command>
  ```

  RCON listens only inside the container, with a password the image
  generates.
- A player can join as someone else and use their inventory and location.
- Skins do not load. Player data is keyed by offline UUIDs, so switching to
  online mode later gives every player a new, empty inventory unless the data
  is migrated.

To restrict access later, either turn online mode and the whitelist back on
(`ONLINE_MODE: 'true'`, `ENABLE_WHITELIST: 'true'`, `ENFORCE_WHITELIST: 'true'`)
or add EasyAuth (`easyauth:tg9zq3cP` for 3.5.2) with its global password. That
mod was tested on 2026-11-28: set `premium-auto-login=false` in
`config/EasyAuth/main.conf`, then run `auth setGlobalPassword '<password>'`.
Only the BCRYPT hash is stored, in `config/EasyAuth/technical.conf`, so the
password stays out of Git.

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
6. **Connect** to `mine.diogo-nb.com.br` from Minecraft Java 26.3.

## Resources

The VPS has 2 vCPU and 7.8 GiB of RAM shared with every other service.

| Setting | Value | Reason |
|---|---|---|
| Container memory | 4.5 GiB | What is left after the other services' current use (2.8 GiB on 2026-11-28), room for them to grow, and about 450 MiB of page cache for Postgres |
| Heap | 3.25 GiB, fixed (`-Xms` = `-Xmx`, pre-touched) | The whole heap is resident from startup, so the footprint is known at deploy time instead of growing later. On Paper, a 3.5 GiB heap used 4.0 GiB idle, too close to the limit once players add memory outside the heap |
| Swap | None (`memswap_limit` = memory limit) | A swapped-out JVM heap makes garbage collection stall and loads the disk the other services use |
| OOM priority | `oom_score_adj: 500` | If the host runs out of memory, the kernel kills Minecraft before PostgreSQL, Keycloak or the apps |
| CPU | 1.5 cores | Keeps half a core for the other services when the server is busy |
| View / simulation distance | 8 / 6 chunks | Chunk loading and ticking are the main CPU cost |
| Maximum players | 10 | Within what two vCPUs can run |

If the container reaches its limit, Docker restarts only Minecraft; check for OOM restarts in Dokploy or Beszel. Dokploy's own server has no memory limit and used about 1 GB after 28 days of uptime. If the other services' use grows past about 3.5 GiB, lower `MEMORY` and the limit together.

Generating new terrain is the heaviest load. Watch tick times with
`rcon-cli tick query`; values that stay above 50 ms mean the server is lagging. If it lags,
lower the view distance first. Watch for Hostinger CPU throttling under
sustained load; the CPU-credit question in `docs/vps-platform.md` is still
open.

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
