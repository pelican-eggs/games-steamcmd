# The Riftbreaker

This egg installs EXOR Studios' dedicated co-op server with SteamCMD and runs it
on Linux amd64 using Pelican's stock `wine_staging` image. SteamCMD installs
dedicated server app `4114030`. Steamworks uses the game App ID `780310`.
[EXOR's dedicated server guide](https://www.exorstudios.com/blog/rb-dedicated-setup)

## Install

Import [egg-the-riftbreaker.json](egg-the-riftbreaker.json) into Pelican and
create a server on a Linux amd64 Wings node. For Direct IP, assign UDP `6321`
as the primary allocation.

The installer fetches Windows depot metadata before `app_update` and checks for
`DedicatedServer.exe` before creating the initial configs. It also seeds
`steam_appid.txt` in the install root and `bin` when those files are absent.
The stock Wine image runs Winetricks with `vcrun2022 d3dcompiler_47` and keeps
the prefix in `/home/container/.wine`. The first launch can take several
minutes. Pelican marks the server Running when it logs `ServerGameplayState`.

## Startup

| Profile | Config file | Behavior |
| --- | --- | --- |
| Open Campaign | `server/riftbreaker-open.cfg` | Starts a new Open Campaign. Defaults to the Radioactive Desert on Normal. |
| Story Campaign | `server/riftbreaker-story.cfg` | Starts the guided campaign in the Tropical Zone. |
| Survival | `server/riftbreaker-survival.cfg` | Starts a base-defense mission in the selected biome. |
| Existing Save | `server/riftbreaker-save.cfg` | Opens an existing slot. Enter its exact name in **Save slot** before starting. |
| Manual | `server/riftbreaker-manual.cfg` | Uses the operator-edited config as-is. |

Wings updates the managed files before startup with the Panel values for
server name, player limit, pause when empty, networking and broadcast. It
also applies the Open Campaign and Survival biomes, formats difficulty for
each new-world profile, and writes the save name for Existing Save. The
installer seeds the lines Wings needs to match. Restore any managed line
you remove if you want Wings to keep updating it.

Set join and RCON passwords in the active config file, and keep configs and
backups private. Keep the Wings volume, including `.wine`, to retain saves
and the Wine prefix across starts.

## Networking

- **Direct IP:** Set **Disable Steam networking** to `1`, keep broadcast at
  `0`, and use UDP `6321` as the primary allocation. Verify reachability
  from the client network before advertising the server.
- **Steam:** Set **Disable Steam networking** to `0`. Broadcast `1` requests
  a public listing. If joining by Steam ID, use the server identity reported
  after startup, as it can change on restart.
- In **Manual**, set networking and broadcast in the config file itself.

## Qualification

A new Wings server with a clean volume completed installation and launched
Open Campaign on stock `wine_staging`. The log showed `ServerGameplayState`,
the ice biome on Hard, empty-world pause, and a completed save. Wings wrote
the selected values to all four managed configs and the Manual config
retained its seeded values. Story Campaign, Survival, and Existing Save
were checked at the config-file level in this run.

A Steam-mode client join, public Steam browser listing, and offsite Direct IP
remain to be independently verified on the stock image.

OpenAI Codex assisted with implementation, testing, and documentation under
the submitting operator's direction.
