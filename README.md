<img width=100% height="200" alt="editor live banner" src="https://github.com/user-attachments/assets/0212bf1f-70ac-41cf-87bf-800fb730ee5d" />

collaborative level editor for geometry dash (currently for 2.2091 + geode 6.1.0).
edit levels together in real time, chat in-game, see who's selecting what, check audit logs, and playtest with ghosts (plus optional globed integration).

> note: this is a side-loaded mod, not on the geode index yet. grab the latest `.geode` from the [releases](../../releases) page.

## supported platforms
- **windows** (geode `6.1.0`, gd `2.2091`)
- **android** (geode `6.1.0`, gd `2.2091`) — same `.geode` build in releases
- **server:** linux (`editor-live-linux-amd64`), windows (`editor-live-windows-amd64.exe`), or pterodactyl

## what's in it (`v0.6.1`)
- **real-time editing:** build together live — placing, moving, rotating, scaling, flipping, deleting, and trigger edits all sync instantly
- **big level support:** upload and edit huge levels (up to `350,000` objects, tested with ORBIT by MindCap)
- **loading screen:** input-blocking syncing screen while joining a level so nobody messes up the load
- **level settings sync:** song, background/ground colors, and level options stay in sync for everyone
- **saved servers & room browser:** save your favorite servers, search/filter rooms, password-protect rooms, and view room details before joining
- **see everyone working:** colored outlines around what others have selected, live player cursors (works on pc and mobile touch), custom cursor color, and **`Shift + T`** pings
- **live playtesting & follow:** see other players' ghosts while they playtest (or during save & play), spectate/follow them, plus optional globed support
- **startpos manager:** see all start positions in the level, jump straight to any of them, and claim/share your own
- **chat, roles & icons:** in-game room chat, player icons you can change live without reconnecting, and owner/editor/viewer roles (with ownership transfer)
- **clean audit log:** grouped edit history with icons, filters (`Create` / `Update` / `Delete` / `Meta` / `Join/Leave`), and a **Go** button to jump to where edits happened
- **save to local & auto-updates:** save any shared level into my levels anytime, and update straight from github inside the mod

## installing the mod
1. make sure you're on **geometry dash 2.2091** with **geode 6.1.0**.
2. download `daidehunn.editor-live.geode` from the latest [release](../../releases).
3. drop it into your `geode/mods/` folder (or install it through geode's mod loader).
4. dependencies (auto-fetched / required):
   - `geode.node-ids` (`>=v1.23.3`)
   - `dankmeme.argon` (`>=2.0.0-beta.1`) — make sure you're signed into your gd account
   - `dankmeme.globed2` (`>=2.3.0`) — optional, for full playtest sync

after installing once, use the **updates** button in **live levels** (it also checks silently on first open) to update straight from github releases without manually replacing the `.geode` mod file.

## connecting to a server
1. open **my levels** (or the creator menu) and click the **live** button.
2. pick a saved server (or hit **+ add** to save one with a name, `IP:Port` like `127.0.0.1:8081`, and **TLS** toggle).
   - leave **TLS** **OFF** for localhost or virtual lans (like zerotier, radmin, hamachi, etc.)
   - turn **TLS** **ON** for tls-encrypted public servers (if you want lol)
3. hit **join** (argon verifies your gd account automatically).
4. pick a room to view/play, or hit **+ new shared level** to start a blank one or upload one of your local levels.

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
- `version` — print server version
- `status` — uptime, active rooms, player/object counts
- `rooms` — list active rooms + connected players (`id`, `aid`, `role`)
- `room [id|leave]` — select/show/leave an active room so `say` and `kick` don't need the room id
- `role list` — list server roles (`username (aid): role`)
- `role set <aid_or_username> admin|user` — manage server admins
- `say [room] <text>` — send a system message to a room
- `kick [room] <id_or_name> [reason]` — kick a player
- `backup [path]` — create an online sqlite backup
- `stop` — graceful shutdown

### pterodactyl
if you use a server manager, specifically pterodactyl, `egg-editor-live.json` is attached to every release.

## saving levels
- inside the editor, open **live** → **save to local** to save a normal copy into my levels.
- from the **live levels** room details view, hit **save to local** to download it locally without joining.

## bugs & feedback
open an issue in this repo with:
- what you were doing
- whether it happened on the mod or server
- any error text from the popup / console / logs

## credits
built with [geode](https://geode-sdk.org/), [argon](https://github.com/dankmeme01/argon), [globed](https://globed.dev/), and [wsx](https://github.com/dankmeme01/wsx).
