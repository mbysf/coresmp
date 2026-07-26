# CoreSMP Plugin

Custom Paper plugin: green-icon scoreboard, C Coins, crate keys, shards spawner shop, and 3 NPCs
(Shop / Orders / Auction). Built as normal Java source — **I can't compile a jar directly in this chat**
(no access to Maven's package repository from here), so you have two easy ways to get the actual `.jar`:

## Option A — GitHub Actions (no install needed, recommended)
1. Create a new **empty** GitHub repo (public or private).
2. Upload this entire folder to it (drag-and-drop on github.com works, or `git push`).
3. Go to the **Actions** tab — it builds automatically on push.
4. Open the finished run → download the `CoreSMP-plugin` artifact → unzip → you get `CoreSMP.jar`.
5. Drop `CoreSMP.jar` into your server's `/plugins` folder and restart.

## Option B — Build locally
Requires Java 17+ and Maven installed.
```
mvn clean package
```
The jar appears at `target/CoreSMP.jar`.

## Cross-play (Java + Bedrock)
This plugin doesn't handle cross-play itself — for that you still need **Geyser** + **Floodgate**
plugins on your Paper server (separate, free, install once). I can walk you through that setup too if you want.

## First-time setup on your server
1. Put `CoreSMP.jar` in `/plugins`, start the server once so it generates `plugins/CoreSMP/config.yml`.
2. Edit `config.yml` to tweak shop prices, crate rewards, shard-shop spawners, RTP radii, home limits.
3. As OP, stand where you want an NPC and run:
   - `/npc spawn shop` — tiered shop (Pickaxe / Chest / Beef sections, shulker color picker)
   - `/npc spawn shards` — shards spawner shop
   - `/npc spawn crate` — right-click to open a crate with a key
   - `/npc spawn orders` — Order Broker: sellers list bundles of items here
   - `/npc spawn auction` — Auctioneer: buyers browse & buy listings here
   - `/npc spawn guide` — Guide: right-click opens an Arabic instructions book (edit content in `config.yml` under `guide-book:`)
4. `/coreadmin give <player> <money|ccoins|shards|keys> <amount>` to grant currency.
5. `/crate additem <material> <amount> <weight>` / `/crate removeitem <index>` / `/crate list` to edit crate loot in-game.

## Player commands
- `/shop` — same tiered shop menu as the Shop NPC
- `/rtp` — pick Overworld / Nether / End, 5-second countdown (cancels if you move), safe landing (no lava, no void)
- `/sethome <name>` and `/tphome <name>` — multiple named/numbered homes (default cap 10, configurable)
- `/tpa <player>` — ask to teleport to someone; `/tpahere <player>` — ask them to teleport to you; `/tpaccept` / `/tpdeny`
- `/auction` — browse and buy listings

## How selling works (Order Broker → Auction)
1. Right-click the Order Broker NPC. A 45-slot GUI opens — drag in any number of item stacks.
2. Click the emerald **Confirm & Set Price** button (or the barrier **Cancel** button to back out — items are always returned if you close the GUI without confirming).
3. Type the price in chat: plain numbers, or with `k`/`K` (thousand) or `m`/`M` (million) suffixes — e.g. `500`, `5k`, `2.5m`. Type `cancel` to abort and get your items back.
4. The bundle appears in the Auctioneer's browse GUI for other players to buy as a whole for that price.

I used a **chat prompt** for the price instead of a literal sign GUI — same "type a number" experience for the player, but far more reliable across Minecraft versions than programmatically opening a sign edit screen. Let me know if you specifically want the literal sign instead and I'll swap it in.

## How the scoreboard works
- Green ■ icons next to each stat (Minecraft doesn't support real icon images without a resource pack —
  colored symbols are the standard look for this).
- Players get **1 C Coin every minute** played, and **1 free crate key every 30 minutes** (both configurable
  in `config.yml` under `economy:`).
- Key countdown, playtime, and ping update live every second.

## Registration / login gate
- First join → teleported to the **registration spawn**, blinded, frozen in place (can still turn their head,
  can't move/build/break/drop items/take damage/chat/run other commands).
- New player: `/register <password> <confirmPassword>` — creates the account, logs them in immediately,
  teleports to **main spawn**.
- Returning player: `/login <password>` — 5 wrong attempts in a row kicks them.
- `/dcsupport` works even before logging in — sends your configured Discord invite link.
- **Admin recovery:** `/passfind <username>` (OP only) shows that player's stored password in chat.
- **Set the two spawn points** (do this before players join, otherwise it falls back to world spawn):
  stand where you want it and run `/setregspawn` (the locked-down registration area) and `/setmainspawn`
  (where they land after logging in, i.e. where your NPCs/crates are).

⚠️ **Security note:** passwords are stored in plain text in each player's data file specifically so
`/passfind` can show them back to you. This is a lightweight anti-grief gate for a private RP server —
tell your players **never to reuse a real password** here. It is not meant to withstand someone with
console/file access to your server, only randoms joining and messing with the world before you know who they are.

## Discord announcements
Every `discord.announcement-interval-minutes` (default 5), the server broadcasts your invite link in chat,
styled as coming from **Core**: `[Core] Have an issue? Open a ticket on our Discord: <link>`. Set your real
invite link in `config.yml` under `discord.invite-link`, and edit `discord.announcement-message` to change
the wording (`{link}` is replaced automatically).

## Cross-play: Java + Bedrock, any version
This plugin doesn't do this part itself — it needs two more (free, well-established) plugins on your Paper server:
- **Geyser** — translates the Bedrock protocol so phone/console/Bedrock-PC players can connect at all.
- **Floodgate** — lets those Bedrock players join without owning a Java account.
- **ViaVersion** (+ **ViaBackwards**, **ViaRewind**) — lets Java players on *any* version (old or new) connect
  to your server regardless of what version the server itself runs.

Install: download each `.jar` from their official sites/Modrinth/Spigot pages, drop them in `/plugins`, restart,
then set the Geyser port in `geyser-config.yml` (usually 19132, forwarded on your host). I can walk through the
exact config once you tell me how your server is hosted (Pterodactyl, a VPS, etc. — you mentioned Pterodactyl
for your Discord bot before, so if it's the same box the steps are similar).

## Discord webhook logging
Your three webhook URLs are already in `config.yml` under `discord-webhooks:`. They fire automatically:
- **joins-url** — every join and leave
- **punishments-url** — every warn/kick/ban/unban/mute/unmute
- **purchases-url** — every shop purchase, shards purchase, auction buy, and new Order Broker listing

If you ever want to rotate a webhook (delete and recreate it in Discord), just paste the new URL into
`config.yml` and run `/coreadmin reload`.

## Basic punishment commands (admin only)
Added so the punishments webhook has something to log:
- `/warn <player> <reason>`
- `/kick <player> [reason]`
- `/ban <player> [reason]` / `/unban <player>`
- `/mute <player> <duration|perm> <reason>` (duration like `10m`, `2h`, `1d`) / `/unmute <player>`

Mutes are in-memory only right now (they reset if the server restarts) — say the word if you want them
to survive restarts and I'll persist them to disk.

## Ideas you didn't ask for, but I'd genuinely consider
- **Grief/rollback protection** (CoreProtect or similar) — lets you undo damage from a griefer instead of just banning them.
- **Persist mutes to disk** (see above) so they survive a restart.
- **A first-join tutorial** pointing new players at the Guide NPC and `/help`/`/rules`.
- **World border** so RTP/exploration doesn't let people wander into ungenerated chunks forever.
- **Vote/reward system** (Votifier) if you list the server on Minecraft server list sites — free player growth.

Happy to build any of these next — just say which.
