# editor live

collaborative level editor for geometry dash (currently for 2.2091 + geode 6.1.0).
edit levels together in real time, chat in-game, see who's selecting what, check audit logs, and playtest with ghosts (plus optional globed integration).

> note: this is a side-loaded mod, not on the geode index yet. grab the latest `.geode` from the [releases](../../releases) page.

## supported platforms
- **windows** (geode `6.1.0`, gd `2.2091`)
- **android** (geode `6.1.0`, gd `2.2091`) — same `.geode` build in releases
- **server:** linux (`editor-live-linux-amd64`), windows (`editor-live-windows-amd64.exe`), or pterodactyl

## what's in it
- real-time object sync (create, move, rotate, scale, flip, delete, popups, triggers)
- paced large-level uploads (up to `350,000` objects, tested with ORBIT by MindCap)
- level metadata sync (song, bg/ground colors, settings)
- multi-level server hub with argon auth + inline room details view
- live player selections, playtest ghosts, and optional globed playtest sync (need testing)
- room chat, player icons, role-colored pusab names (server admin / room owner / editor / viewer)
- per-room audit log with object/edit button icons + save any room back to local

## installing the mod
1. make sure you're on **geometry dash 2.2091** with **geode 6.1.0** (may chnage in future).
2. download `daidehunn.editor-live.geode` from the latest [release](../../releases).
3. drop it into your `geode/mods/` folder (or install it through geode's mod loader).
4. dependencies (auto-fetched / required):
   - `geode.node-ids` (`>=v1.23.3`)
   - `dankmeme.argon` (`>=2.0.0-beta.1`) — make sure you're signed into your gd account
   - `dankmeme.globed2` (`>=2.3.0`) — optional, for full playtest sync

## connecting to a server
1. open **my levels** (or the creator menu) and click the **live** button.
2. enter the server address (just `IP:Port`, like `127.0.0.1:8081`) and optional server token if the host requires one.
   - leave **TLS** **OFF** (`ws://`) for localhost or virtual lans (like zerotier, radmin, hamachi, etc.)
   - turn **TLS** **ON** (`wss://`) for tls-encrypted public servers (if you want lol)
3. click **connect** (argon verifies your gd account automatically).
4. pick a room to join, or hit **+ new shared level** to start a blank one or upload one of your local levels.

## hosting your own server
grab `editor-live-linux-amd64` (or `editor-live-windows-amd64.exe` for windows) from the latest [release](../../releases).

### quick run
```bash
AUTH_MODE=argon ./editor-live-linux-amd64 serve --addr 0.0.0.0:8081 --db ./data/editor-live.db
```

### useful env vars
- `AUTH_MODE`: `argon` (recommended), `token`, or `none`
- `SERVER_TOKEN`: required when `AUTH_MODE=token`
- `SESSION_SECRET`: secret for signing argon session tokens (set a random string in production)
- `ALLOW_BOT_TOKEN`: `true` if you want the cli bot to connect alongside argon auth

### server console commands
- `help` — list commands
- `status` — uptime, active rooms, player/object counts
- `rooms` — list active rooms + connected players (`id`, `aid`, `role`)
- `role list` / `role set <account_id> admin|user` — manage server admins
- `say <room> <text>` — send a system message to a room
- `kick <room> <id_or_name>` — kick a player
- `backup [path]` — create an online sqlite backup
- `stop` — graceful shutdown

### pterodactyl
if you use pterodactyl, `egg-editor-live.json` is attached to every release.

## saving levels
- inside the editor, open **live** → **save local** to save a normal copy into my levels.
- from the **live levels** list, hit **save** on any room card to download it locally without joining.

## bugs & feedback
open an issue in this repo with:
- what you were doing
- whether it happened on the mod or server
- any error text from the popup / console / logs

## credits
built with [geode](https://geode-sdk.org/), [argon](https://github.com/dankmeme01/argon), [globed](https://globed.dev/), and [wsx](https://github.com/dankmeme01/wsx).

*why wsx?* geometry dash and geode don't ship a built-in websocket client, and blocking sockets would freeze the game. `wsx` handles async websockets on geode's coroutine runtime with built-in tls (`wss://`), keeping real-time edits smooth without extra dependencies.
