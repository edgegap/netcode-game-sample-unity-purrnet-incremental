# Hosting the Incremental sample on Edgegap

This fork of [PurrNet-Incremental-Sample](https://github.com/PurrNet/PurrNet-Incremental-Sample) runs the game on [Edgegap](https://edgegap.com) dedicated servers. Every player is a client of a headless server that Edgegap runs close to them. No one hosts.

**Start** has two modes:

- **Direct connection (default).** Clients connect to a server address and port. Use it to test locally first, then against a deployment you start with the Edgegap API or the plugin. No matchmaker needed.
- **Edgegap Matchmaker (optional, off by default).** Players click **Find Match**. The [Edgegap Matchmaker](https://docs.edgegap.com/learn/matchmaking) groups them, Edgegap starts a server near them, and every client connects to it automatically.

In both modes the server stops its own Edgegap deployment once the match is empty, so idle servers don't cost money. The game client never holds an Edgegap API token.

**Tested versions:** Unity `6000.3.11f1`, PurrNet `v1.22.0-beta.11` (commit `a311c06`), Edgegap Unity SDK `3.5.5`, with the PurrNet `UDPTransport`; e2e verified on Edgegap on 2026-10-15. `Packages/manifest.json` pins both packages to these tags. In both modes, two players connected and played on the same Edgegap server. In matchmaker mode, both were matched onto the same server about 35 s after clicking Find Match. Each time, the server stopped its own deployment after the players left.

## What this fork adds

The upstream game is unchanged, apart from one fix (see [Upstream changes](#upstream-changes)). Everything Edgegap-specific lives in `Assets/Edgegap/` and adds itself at runtime, so `GameScene` is not modified and syncing new upstream releases stays easy.

| File | Role |
|---|---|
| `Assets/Edgegap/Resources/EdgegapSettings.asset` | All settings: mode, ports, matchmaker URL and token. |
| `Assets/Edgegap/EdgegapBootstrap.cs` | Runs before the scene loads. In builds, it turns off PurrNet's auto start and adds the components below. In the Editor, play mode keeps PurrNet's normal host + clone flow unless **Apply In Editor** is ticked. |
| `Assets/Edgegap/EdgegapServerLifecycle.cs` | Server builds. Starts the PurrNet server on `0.0.0.0:7777`. On Edgegap, stops the deployment when nobody joins within 120 s or 30 s after the last player leaves. Logs `N player(s) connected.` |
| `Assets/Edgegap/EdgegapConnectPanel.cs` | Client builds. The connect panel: address and port (direct), or Find Match (matchmaker). Reloads the scene when the connection drops. |
| `Assets/Edgegap/EdgegapMatchmakingClient.cs`, `EdgegapMatchmakingDTOs.cs` | Matchmaker mode only. Creates a ticket, waits for `HOST_ASSIGNED`, then connects to the server's public IP and external port. |
| `Assets/Edgegap/Editor/EdgegapPluginBuild.cs` | Command-line entry point for the plugin's **Build server** (scripted tests, CI): `Unity -batchmode -projectPath . -executeMethod EdgegapPluginBuild.BuildServer -logFile build-server.log`. Same output, `Builds/EdgegapServer/`. |
| `.dockerignore` | The plugin builds the image with the project root as Docker context. This file sends only `Builds/EdgegapServer/` to Docker instead of the whole project. |
| `matchmaker-config.json` | Matchmaker configuration, used by `scripts/edgegap-setup`. |
| `scripts/edgegap-setup.ps1`, `scripts/edgegap-setup.sh` | Set up the Edgegap side through the API: registry, image push, app version, matchmaker. See [Set up with the API](#set-up-with-the-api). |
| `Packages/manifest.json` | Adds the [Edgegap Unity plugin](https://github.com/edgegap/buildtool-unity-plugin) (`com.edgegap.unity-servers-plugin`, `#3.2.2`), which builds, containerizes, uploads and deploys the server from **Tools → Edgegap Server Hosting**, and `com.edgegap.unity-sdk` pinned to `3.5.5`, and pins PurrNet to `v1.22.0-beta.11` instead of its `dev` branch. See [Package versions](#package-versions). |

## Requirements

- On Windows, keep the project path short (for example `C:\w\purrnet`). Unity's package cache and server build can fail with `DirectoryNotFoundException` under long paths such as `OneDrive\Desktop\...`.
- Unity 6 (`6000.3.x`) with the **Linux Build Support (Mono)** and **Linux Dedicated Server Build Support** modules, plus the module for your client platform.
- [Docker Desktop](https://docs.docker.com/get-docker/), running.
- An [Edgegap account](https://app.edgegap.com) (the free tier is enough).

The sample uses UDP, so clients are desktop builds (Windows, macOS, Linux). WebGL would need PurrNet's `WebTransport` and a WebSocket port with TLS Upgrade on the app version.

## 1. Build and play locally

Open the project in Unity 6, then **Tools → Edgegap Server Hosting**:

1. **Connect your Edgegap Account**: **Sign in with Edgegap** (or paste a token from **Get token**), then **Validate**.
2. **Build Your Game Server**: **Build server**. The output goes to `Builds/EdgegapServer/`.
3. **Containerize Your Server**: set **Image Name** to `purrnet-incremental`, leave **Image Tag** empty (the plugin uses the current UTC time) and the Dockerfile path on its default, then **Containerize with Docker**.
4. **Test Your Server Locally**: set **Optional Docker Run Parameters** to `-p 7777:7777/udp`, then **Deploy local container**. The plugin passes mock Edgegap variables (`gameport` on 7777), so Docker Desktop shows `Edgegap Server | Starting server on 0.0.0.0:7777.`
5. Build the client (**File → Build Profiles**, any desktop platform) and start it twice. Each window shows the connect panel with `127.0.0.1` / `7777`. Click **Connect** in both. The server logs `Edgegap Server | 2 player(s) connected.`

The mock variables make the server behave as on Edgegap: it exits 120 s after start if nobody joins, or 30 s after the last player leaves. Click **Terminate** before the next **Deploy local container**.

Play mode in the Editor still works as upstream: it starts a host, and a ParrelSync clone joins it.

## 2. Play on an Edgegap server (direct connection)

Still in the plugin window:

1. Push the image and create the app version with the API script (see [Set up with the API](#set-up-with-the-api)):
   ```powershell
   $env:EDGEGAP_API_TOKEN = "token <your API token>"
   ./scripts/edgegap-setup.ps1 -Image purrnet-incremental:<tag> -Only registry
   ```
   `<tag>` is the tag the plugin's **Containerize with Docker** step printed. The script pushes with short-lived registry credentials, creates the application and a version named with the UTC time, and adds the port `gameport` `7777` **UDP**.
2. **Deploy a Server on Edgegap**: in the plugin, pick the application and version, then **Deploy to cloud**. When it's ready, note the host (`<id>.pr.edgegap.net`) and the external port of `gameport` (plugin window, or `GET /v1/status/<request_id>`).
3. Start two clients, enter that host and port in the connect panel, and click **Connect**.

Once both players leave, the server stops its own deployment after 30 s. **Stop last deployment** in the plugin stops it right away.

## 3. Turn on the Edgegap Matchmaker (optional)

The matchmaker is off by default. Turn it on once direct connection works:

1. Run `./scripts/edgegap-setup.ps1 -Only matchmaker -Tag <version name>` (or the `.sh` version). It creates a free matchmaker from `matchmaker-config.json`, using your application and version, starts it, and prints its **URL** and **Auth Token**.
2. Select `Assets/Edgegap/Resources/EdgegapSettings.asset`. Tick **Use Edgegap Matchmaker**, then paste the printed URL into **Matchmaker Url** and the Auth Token into **Matchmaker Auth Token**. **Profile** is the profile name from `matchmaker-config.json` (`casual`); change it if you rename the profile, or add your own to a shared matchmaker. The Auth Token is meant for game clients: it only allows matchmaking calls and gives no access to your Edgegap account.
3. Rebuild the client, start it twice and click **Find Match** in both. The status goes through searching → match found → joining → connected, and both players land on the same server.

The `casual` profile matches 2 to 4 players.

**Playing alone:** the profile lowers `min_team_size` to 1 after 20 s, and tickets expire after 30 s (`ticket_expiration_period`). With the earlier shape (`"30"` expansion to 1, 5-minute expiration) on matchmaker 3.3.2, a lone ticket in Edgegap's FishNet sample was only given a server around its expiry, so the expiration is now 30 s to keep that wait short. If no server comes before the ticket expires, the panel shows "No match found in time, try again." To play alone, use direct connection, or test the matchmaker with two clients.

**Known limitation:** the server does not check that a connecting player holds a matchmaker ticket for this match, so anyone who learns the server address can join. Deployments stop themselves when no one joins or everyone leaves, which limits cost. Before production, validate each player against the match's tickets (`MM_TICKET_IDS` / the matchmaker API) or an auth token.

## Set up with the API

`scripts/edgegap-setup.ps1` (Windows, PowerShell) and `scripts/edgegap-setup.sh` (bash, needs `curl` and `jq`) do the Edgegap side through the API, with an API token from **User Settings → Tokens**:

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"
./scripts/edgegap-setup.ps1 -Image purrnet-incremental:<tag>
```

```bash
export EDGEGAP_API_TOKEN="token <your API token>"
./scripts/edgegap-setup.sh --image purrnet-incremental:<tag>
```

It creates your container registry if needed, signs in with a short-lived credential (deleted after the push), pushes the image, creates the application `purrnet-incremental` and a version named with the UTC time (`gameport` 7777 UDP), then creates the free matchmaker `purrnet-incremental` from `matchmaker-config.json`, starts it, and prints the URL and token. It is safe to run again: it reuses what exists. `-Delete` removes the matchmaker. Options: `-App`, `-Name`, `-Tag`, `-Only registry|matchmaker`.

The same calls with curl:

```bash
API=https://api.edgegap.com; H="authorization: $EDGEGAP_API_TOKEN"
# registry (idempotent) and a short-lived credential
curl -X POST $API/v3/container-registry -H "$H"
curl -X POST $API/v3/container-registry/short-lived-credentials -H "$H" -H 'content-type: application/json' -d '{"label":"purrnet"}'
#   -> docker login registry.edgegap.com --username <username> --password-stdin  (secret on stdin), docker push, then:
curl -X DELETE $API/v3/container-registry/short-lived-credentials/<id> -H "$H"
# application and version
curl -X POST $API/v1/app -H "$H" -H 'content-type: application/json' -d '{"name":"purrnet-incremental","is_active":true,"image":"<base64 icon>"}'
curl -X POST $API/v1/app/purrnet-incremental/version -H "$H" -H 'content-type: application/json' -d '{"name":"<tag>","docker_repository":"registry.edgegap.com","docker_image":"<project>/purrnet-incremental","docker_tag":"<tag>","registry_profile":"Edgegap","req_cpu":1024,"req_memory":2048,"req_video":0,"max_duration":60,"ports":[{"port":7777,"protocol":"UDP","to_check":true,"tls_upgrade":false,"name":"gameport"}]}'
# matchmaker: config = matchmaker-config.json without "version"
curl -X POST $API/v3/managed-services/matchmaking/instances -H "$H" -H 'content-type: application/json' -d '{"name":"purrnet-incremental","config":{...},"tier":"free","location":null,"service_version":"3.3.3"}'
curl -X POST $API/v3/managed-services/matchmaking/instances/<id>/start -H "$H"
curl $API/v3/managed-services/matchmaking/instances/<id>/access -H "$H"   # url + token
```

You can also do these steps in the [Edgegap dashboard](https://app.edgegap.com).

## Command-line options

Command-line options override `EdgegapSettings` in builds. They're useful for scripted tests and for Edgegap's `UNITY_COMMANDLINE_ARGS` variable.

| Option | Effect |
|---|---|
| `-edgegapAddress <host> -edgegapPort <port>` | Direct connection address and port |
| `-edgegapConnect` | Connect directly on startup |
| `-edgegapMatchmaker true\|false` | Turn matchmaker mode on or off |
| `-edgegapMatchmakerUrl <url> -edgegapAuthToken <token>` | Matchmaker URL and Auth Token |
| `-edgegapProfile <name>` | Matchmaker profile name (default `casual`) |
| `-edgegapFindMatch` | Find a match on startup |
| `-edgegapListenPort <port>` | Server listen port (must match the app version's internal port) |

For example, two clients that join a deployment straight away:

```bash
Game.exe -screen-fullscreen 0 -edgegapAddress 1a2b3c4d5e6f.pr.edgegap.net -edgegapPort 31234 -edgegapConnect
```

## Shipping a new server build

In the plugin, **Containerize with Docker** builds the image with a fresh timestamp tag. Then run `./scripts/edgegap-setup.ps1 -Image purrnet-incremental:<tag>` to push it and create the matching version. If you use the matchmaker, delete it with `-Delete` and run the script again, so the new instance points to the new version.

For CI, [edgegap/deploy-action](https://github.com/edgegap/deploy-action) creates the new version from an existing one, smoke-tests it and promotes it.

## Upstream changes

The fork changes one upstream line. `ResourceSpawner.InitSeed` is now `[ObserversRpc(runLocally: true, bufferLast: true)]`. Without `runLocally`, a dedicated server never receives its own seed, so it never spawns trees. Hosts weren't affected, because their local client receives the RPC. PurrNet skips the local client when `runLocally` is set, so host mode still runs it once.

## Syncing with upstream

```bash
git remote add upstream https://github.com/PurrNet/PurrNet-Incremental-Sample.git
git fetch upstream
git merge upstream/main
```

Edgegap files live in their own folder, so conflicts are limited to `Packages/manifest.json`, `Packages/packages-lock.json` and the one line above. After merging, rebuild the server and run the two-client test again.

## Package versions

`Packages/manifest.json` pins the git packages to the versions the sample was tested with, so every clone builds the same code:

- [buildtool-unity-plugin](https://github.com/edgegap/buildtool-unity-plugin) `#3.2.2` (release tag), the Edgegap Unity plugin. Editor only: it isn't included in game builds.

- [edgegap-unity-sdk](https://github.com/edgegap/edgegap-unity-sdk) `#3.5.5` (release tag).
- [PurrNet](https://github.com/PurrNet/PurrNet) `#v1.22.0-beta.11`, the tag on commit `a311c06`. The sample previously followed PurrNet's `dev` branch.

To move to a newer release, change the tag after `#` in `manifest.json` (for example `#3.5.6` for the SDK), let Unity resolve it, then rebuild the server and run the two-client test again.

## Notes

- The game uses PurrNet's permissive network rules (owner-authoritative movement and harvesting), as upstream does. That keeps the sample responsive but trusts clients. A competitive game should use stricter rules.
- Free tier: one deployment at a time, and the matchmaker restarts every 3 hours (its URL and token stay the same).
- Next steps for a real game: check the client's ticket ID on the server (`MM_TICKET_IDS`, see the known limitation above), handle players joining a match in progress (backfill), and move to a production matchmaker tier before launch.
