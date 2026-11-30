# The Riftbreaker

This egg installs EXOR Studios' dedicated co-op server and runs it under
Wine on Linux amd64. Game clients use Steam app `780310`. SteamCMD
downloads the dedicated tool, app `4114030`, directly into the server
volume. See [EXOR's dedicated server guide](https://www.exorstudios.com/blog/rb-dedicated-setup).

## Install

Import [egg-the-riftbreaker.json](egg-the-riftbreaker.json) into Pelican.
This draft depends on the official image from [Yolks #387](https://github.com/pelican-eggs/yolks/pull/387).
For a disposable test before publication, build that Yolk and use an
exact local image reference on the test instance.

The installer requests Windows depot metadata explicitly before
`app_update`. A cold anonymous SteamCMD run could sign in successfully
but exit with `Missing configuration` if it never fetched the app record.
The targeted metadata request fixed that failure. The installer checks
for `DedicatedServer.exe` before seeding a config and preserves an
existing manual config.

The image-owned launcher prepares a persistent Wine prefix on the
first start. That can take several minutes. The Pelican startup marker
is `ServerGameplayState`. For a clean stop, use the Panel Stop action.

## Configure the server

| Startup setting | Behavior |
| --- | --- |
| Config source | Panel renders `server/riftbreaker-panel.cfg`. Manual mode reads `server/riftbreaker.cfg`. |
| Server name | Display name for the session. |
| Players | One to four. Four is the default. |
| Pause when empty | Pauses the world when all players leave. Enabled by default. |
| Networking | Direct IP or Steam. |
| Steam browser broadcast | Requests listing in Steam mode. Disabled by default. |
| World mode | Open Campaign, Story Campaign, Survival, or Existing Save. |
| Starting biome | Used by Open Campaign and Survival. |
| Difficulty | Easy, Normal, Hard, or Brutal in the mode's native format. |
| Save slot | Exact save name used only for Existing Save. |

- **Open Campaign** skips the story and starts in a chosen biome. The
  default is the Radioactive Desert on Normal.
- **Story Campaign** follows the guided co-op campaign and starts in the
  Tropical Zone. The starting-biome field does not apply.
- **Survival** runs a base-defense mission in the selected biome.
- **Existing Save** opens the named slot. Leave its name exactly as the game
  reports it.

For Panel mode, add optional `join_password` or `rcon_password` keys to
`server/riftbreaker-secrets.json`. The sample configuration has no
passwords. Keep the config, volume and backups private. Manual mode
expects networking in the file to match the Panel networking choice.

## Join and preserve saves

- **Steam** uses the server's current `steamid:` identity. In the
  game console, use `connect "steamid:SERVER_ID"`. Use the value
  logged after startup because the anonymous identity can change on
  restart. Enable broadcast to request an in-game listing.
- **Direct IP** requires UDP `6321` as the primary allocation. Test
  reachability from the intended client network. This build's console
  uses a typed identity, for example `connect "ip:203.0.113.10:6321"`.
- Persist the Wings volume across image changes. Campaign saves, the
  profile and local settings sit under `.wine-riftbreaker`. Keep
  complete save sets and selected configs in backups. Exclude the
  vendor depots, Wine runtime and earlier archive files.

## Qualification

| Check | Result |
| --- | --- |
| Exact image payload | Built on Linux amd64. The launcher and renderer passed read-only, unprivileged tests. |
| Native Panel export | Panel 1.0.0-rc.4 imported, validated and re-exported all ten settings. It rejected ten invalid inputs. |
| Cold install | First-pass install succeeded with the corrected metadata request on Wings 1.0.0-rc.3 and Steam tool build `22623747`. |
| Runtime with local Yolk | Fresh Normal Story entered gameplay, paused empty and wrote its initial campaign save. A preceding trial stopped and reopened its existing save. |
| Real Steam-ID join | Confirmed on the preceding local-image trial. |
| Official image, public browser, offsite Direct IP | Still pending independent acceptance. |

OpenAI Codex assisted with implementation, testing and documentation under
the submitting operator's direction.
