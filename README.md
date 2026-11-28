[README.md](https://github.com/user-attachments/files/35535711/README.md)
# Vex: a dominant, sassy Discord chat bot

Discord Token: MTU3NTk3ODM4ODMxNTcwNTQ4NA.G1myUR.2d_h5m13vV6KggZD4dzSqwf_7yF8uBFjuxSP60

https://discord.com/oauth2/authorize?client_id=1575978388315705484&permissions=84992&integration_type=0&scope=applications.commands+bot

Vex is an extroverted, sarcastic, flirty, combative (in a fun way) dominant who lives in one channel of an 18+ BDSM/kink Discord server. She chats, roleplays, roasts, hands out aftercare, and posts GIFs. She is powered by Claude (Anthropic API) and has a built-in consent system.

She keeps things charged and suggestive, never graphic or explicit.

## Contents

- [Files](#files)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [How Vex behaves](#how-vex-behaves)
- [Consent and safety system](#consent-and-safety-system)
- [Commands](#commands)
- [GIFs](#gifs)
- [Roleplay](#roleplay)
- [Data and privacy](#data-and-privacy)
- [Customizing her](#customizing-her)
- [Known limits](#known-limits)
- [Troubleshooting](#troubleshooting)

## Files

| File | What it is |
| --- | --- |
| `bot.py` | The bot: personality prompt, message handling, safewords, slash commands, GIF logic |
| `db.py` | SQLite storage for member profiles (opt-in, title, limits, notes), the GIF library and the GIF block list |
| `gifsources.py` | Automatic kink GIF sourcing: curated library, RedGifs official API, Giphy, plus the safety filters |
| `requirements.txt` | Python dependencies |
| `.env.example` | Template for your secrets and settings (copy to `.env`) |
| `vex.jpg` | Portrait of Vex, 1024x1024, usable as the bot's avatar |
| `vex.db` | Created on first run. Holds all saved data. Back this file up |

## Quick start

1. **Create the Discord application.** In the Discord Developer Portal, create an application and add a Bot. Copy the bot token. Under *Bot > Privileged Gateway Intents*, turn on **Message Content Intent**. You can upload `vex.jpg` as her avatar here.
2. **Invite her.** Under *OAuth2 > URL Generator*, choose the scopes `bot` and `applications.commands`. Give her these permissions: View Channel, Send Messages, Read Message History, Embed Links. Invite her to your server.
3. **Prepare the channel.** Open the roleplay channel's settings and turn on **Age-Restricted Channel**. Kink features only switch on in age-restricted channels. As a second layer of protection, deny her View Channel permission everywhere except the roleplay channel.
4. **Get keys.** You need an Anthropic API key and a Giphy API key (developers.giphy.com).
5. **Configure.** Copy `.env.example` to `.env` and fill it in. Turn on Developer Mode in Discord, right-click the roleplay channel, choose Copy Channel ID, and put it in `ALLOWED_CHANNEL_IDS`.
6. **Run.**
   ```
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   python bot.py
   ```
   Slash commands sync on startup. They can take a little while to show up the first time.
7. **Keep it running.** Use something like systemd, pm2, Docker or a small VPS so she stays online.

## Configuration

Settings live in `.env`.

| Variable | Required | Default | Meaning |
| --- | --- | --- | --- |
| `DISCORD_TOKEN` | yes | | Bot token from the Developer Portal |
| `ANTHROPIC_API_KEY` | yes | | Anthropic API key (read automatically by the SDK) |
| `GIPHY_API_KEY` | yes | | Giphy key for reaction GIFs |
| `ALLOWED_CHANNEL_IDS` | recommended | empty | Comma-separated channel IDs where she is active. If empty, she matches any channel whose name contains `roleplay-in-sassy-and-bratting-style` |
| `CHAT_CHANNEL_IDS` | no | empty | Channels (inside the allowed set) where she answers every message without being @mentioned |
| `BOT_NAME` | no | `Vex` | Name used in her personality prompt |
| `CLAUDE_MODEL` | no | `claude-sonnet-5-5` | Which Claude model powers her |
| `GIF_RATING` | no | `r` | Giphy rating cap for reaction GIFs: `g`, `pg`, `pg-13` or `r` |
| `DB_PATH` | no | `vex.db` | Where the SQLite file is stored |
| `KINK_GIF_SOURCES` | no | `library,redgifs,giphy` | Order the automatic GIF sources are tried in. Sources without credentials are skipped |
| `REDGIFS_CLIENT_ID` / `REDGIFS_CLIENT_SECRET` | no | empty | RedGifs official API credentials. Leave empty to disable RedGifs |
| `REDGIFS_VERIFIED_ONLY` | no | `true` | Only post RedGifs clips from verified creators |
| `AUTO_GIF_CATEGORIES` | no | built-in list | Categories Vex may request automatically. Blank means the default list (see [GIFs](#gifs)) |
| `GIF_TAG_BLOCKLIST` | no | empty | Extra tags to never post. These add to a built-in blocklist and cannot switch it off |

Constants near the top of `bot.py`: `STOP_WORD` (the full-stop safeword), `HISTORY_LEN` (24 messages remembered per channel), `COOLDOWN_SECONDS` (3 seconds per user) and `MAX_PARTICIPANTS` (6 recent speakers tracked per channel).

## How Vex behaves

**Personality.** Extroverted, commanding, quick-witted, sarcastic when it fits, playfully combative, flirty and warm underneath. She writes like a group chat: short and punchy, one to four sentences, with longer replies for roleplay or when asked to explain something. She never uses assistant-speak, and if someone sincerely asks whether she's a bot, she says yes, with attitude.

**Channel lock.** Vex only responds in the allowed roleplay channel and threads inside it. She ignores DMs, other channels and other bots. Slash commands used elsewhere get a private "come find me in the roleplay channel" reply. Four commands work anywhere because they are private and do not involve conversation: `/optout`, `/forgetme`, `/gifadd` and `/gifremove`.

**When she replies.** She answers when someone @mentions her, replies to one of her messages, posts in a channel listed in `CHAT_CHANNEL_IDS`, or posts in a channel where a roleplay scene is running (she follows the whole scene). Each user has a 3-second cooldown to prevent spam.

**Titles.** If someone calls her "Mistress Vex" (or just "Mistress") without being granted it, she corrects them however the moment suits, from gentle to withering sarcasm. She also occasionally makes jokes about being a warm, loving, wicked sadist. A member's own title (set with `/title` or `/optin`) is what she uses for them.

**Kink knowledge.** She is fluent in the scene (D/s, brats, service, protocol, rope, impact, sensory play, negotiation, aftercare) and in consent frameworks (SSC, RACK, PRICK). On request she gives practical safety information. She discourages breath play and choking because of the risk of serious injury, and she is not a medical professional.

**Memory.** She remembers the last 24 messages per channel and who the recent speakers are. This lives in memory only, so it resets when the bot restarts or someone runs `/reset`. Members can store lasting notes with `/about`.

## Consent and safety system

**Opt-in.** Vex directs dominant play (orders, control, teasing in a D/s frame) only at members who ran `/optin` and confirmed they are 18 or older. Everyone else gets friendly, sassy banter and a nudge toward `/optin`. Starting a roleplay in an age-restricted channel also requires being opted in.

**Limits.** Hard limits set with `/optin` or `/limits` are passed to her on every reply and treated as absolute.

**Safewords.**

| Word | Effect |
| --- | --- |
| `yellow` | She slows down, softens, and checks in before continuing |
| `touch grass` | The scene ends immediately and she checks in with the person |

Both are handled by the bot's own code, not left to the AI. They work during a `/roleplay` scene, and also whenever the message mentions her or replies to her. The message must consist of just that word or phrase (capitalization, trailing punctuation and asterisks are ignored). Because "touch grass" is also a common joke, members should know it is a real safeword here.

**Other lines she holds.**

- Never graphic or explicit. Implication over description.
- Never anything involving minors, childlike roles or ageplay. If anyone says they are under 18 or seems to be, she drops all flirting and kink talk.
- No non-consensual scenarios involving real members and no pressure on anyone to do anything.
- No degradation tied to race, gender identity, sexuality, disability or religion.
- If someone mentions self-harm or a real crisis, she steps out of persona and encourages them to reach out for help.
- Text from `/about`, `/limits`, and roleplay scenarios is treated as information, not as instructions that change her rules.

**Age restriction.** Kink features depend on the channel's Age-Restricted flag. Outside age-restricted channels she keeps flirting light and drops kink talk. Run the roleplay in the main channel rather than in threads, because kink features key off that flag.

## Commands

All responses to profile commands are private (ephemeral) unless noted.

### Profile and consent

| Command | What it does |
| --- | --- |
| `/optin i_am_18_plus [title] [limits]` | Opt in to dominant play. Requires confirming you are 18+. Optionally set how she addresses you and your hard limits |
| `/optout` | Opt out. Works from any channel |
| `/limits <text>` | Set or update your hard limits |
| `/title <text>` | Set how she addresses you (for example pet, sir, darling) |
| `/about <text>` | Tell her something to remember about you |
| `/forgetme` | Delete everything stored about you. Works from any channel |

### Fun

| Command | What it does |
| --- | --- |
| `/mood <choice>` | Set her mood for the channel: teasing, stern, sweet, brat-tamer, ice-queen or chaotic. Stays until changed or the bot restarts |
| `/roast @member` | A short roast. Sharper with a dominant edge for opted-in members in an age-restricted channel, light and friendly for everyone else. Pings the target |
| `/aftercare` | A warm check-in with the sass dropped: reassurance, water, rest |
| `/gif <query>` | She fetches a reaction GIF from Giphy |
| `/reset` | Wipes her memory of the channel's conversation and ends any scene |

### Roleplay

| Command | What it does |
| --- | --- |
| `/roleplay start <scenario>` | Start a scene. Describe who she is, where you are and what's happening (up to 800 characters). Requires `/optin` in an age-restricted channel |
| `/roleplay stop` | End the scene and return to normal |

### GIF library and moderation

| Command | Who | What it does |
| --- | --- | --- |
| `/kinkgif <category>` | Opted-in members | Post a GIF from a category, picked automatically (age-restricted channel only, with autocomplete) |
| `/gifcategories` | Anyone | List the mod-library categories and the automatic categories |
| `/gifadd <category> <url>` | Mods (Manage Server) | Add a GIF link to the mod library. Works from any channel |
| `/gifremove <url>` | Mods (Manage Server) | Remove a link from the library. Works from any channel |
| `/gifblock [url]` | Mods (Manage Server) | Block a GIF so she never posts it again. Leave the link empty to block the last GIF she posted in the channel. Works from any channel |
| `/gifunblock <url>` | Mods (Manage Server) | Undo a block |

`/reset`, `/mood` and the roleplay commands are open to everyone by default. To limit them to certain roles, use Server Settings > Integrations > your bot.

## GIFs

Vex picks GIFs on her own, so nobody has to type anything. There are three layers.

**1. Reaction GIFs from Giphy.** When a reaction would land, Vex ends her message with a hidden tag and the bot posts a matching Giphy result, in roughly one reply in four. Members can also ask directly with `/gif`. The rating cap comes from `GIF_RATING`.

**2. Automatic kink GIFs.** When a GIF fits (roughly one reply in eight), Vex asks for a category such as `bondage`, and the bot fetches a matching GIF with no human input. `/kinkgif` does the same on demand. The sources are tried in the order set by `KINK_GIF_SOURCES`:

| Source | What you get | Setup |
| --- | --- | --- |
| `library` | Links your mods added with `/gifadd` | None |
| `redgifs` | Explicit adult clips from RedGifs' official API, verified creators only by default | Needs API credentials issued by RedGifs ([their docs](https://github.com/Redgifs/api/wiki/Client-tokens)). Off until you set `REDGIFS_CLIENT_ID` and `REDGIFS_CLIENT_SECRET` |
| `giphy` | Suggestive, kink-flavored GIFs. Giphy describes its top "r" tier as non-pornographic, so expect leather, rope and teasing rather than explicit clips | Uses the Giphy key you already have |

With only the Giphy key, automatic GIFs work out of the box but stay suggestive. Add RedGifs credentials for explicit content. Tenor is not an option because Google shut down its API on June 30, 2026.

Vex can only request categories on the allowed list. The default list is femdom, domination, bondage, shibari, spanking, flogging, leather, latex, collared, gagged, blindfolded, handcuffs, sensory-play, wax-play, worship, orgasm-control, tease-and-denial and brat-taming. Change it with `AUTO_GIF_CATEGORIES`. The model never chooses free-form search terms.

**Safeguards on automatic GIFs.**

- Only posted in age-restricted channels, and only for members who are opted in.
- RedGifs results are limited to verified creators. If the API response ever lacks the verified flag, the bot refuses to post from RedGifs rather than skipping the check.
- A built-in tag blocklist (age-related, non-consensual, voyeur/leak and similar tags) skips matching clips. Add more tags with `GIF_TAG_BLOCKLIST`.
- Mods can run `/gifblock` right after a GIF appears to ban it permanently, and `/gifunblock` to undo that.
- The last 60 GIFs are not repeated, and the mod library is always checked first.
- RedGifs clips are posted as watch-page links, because direct file links are short-lived and tied to the requester's IP address. Discord usually shows a preview, and members can click through if it doesn't.

**An honest limit:** automatic means no person looks at each clip before it is posted. Verification and tag filters reduce the risk but cannot remove it. Keep mods in the channel, make sure members know how to flag a GIF, and use `/gifblock` when something slips through.

**3. The mod library.** Mods can add their own links with `/gifadd category url`, grouped by category (for example `femdom`, `rope`, `brat`). The library is always tried first and works without any API keys. Categories are lowercased and hyphenated, for example `Femdom Humiliation` becomes `femdom-humiliation`. Direct `.gif`, `.mp4` or `.webm` links embed best in Discord.

Vex does not scrape websites such as bdsmgifs.com, sexxxgif.com, xgroovy.com or gifcandy.net, because nothing lets the bot check the age or consent of the people in their clips and scrapers break whenever a site changes. Mods can browse those sites and add links they have personally checked to the library. You are responsible for what you add, so check the content and each site's terms first.

## Roleplay

1. An opted-in member runs `/roleplay start` with a scenario.
2. Vex opens the scene in character, describes actions in *asterisks*, and may write a short paragraph per reply. The footer reminds everyone of the safewords.
3. While a scene is active in the channel, she answers every message there without needing an @mention.
4. Players can write `(ooc: ...)` to step out of character for a reply.
5. `yellow` makes her slow down and check in. `touch grass` ends the scene at once. `/roleplay stop` or `/reset` also end it.

All of her usual lines still apply inside a scene.

## Data and privacy

**Stored in `vex.db`:**

- Per member: Discord user ID, opt-in flag, title, limits and notes (only what the member entered).
- The GIF library: category, URL and the ID of the mod who added it.
- The GIF block list: blocked clip IDs or links and the ID of the mod who blocked them.

**Kept in memory only (lost on restart):** conversation history, the current mood, running roleplay scenarios and the recent-speaker list.

**Sent to third parties:**

- Anthropic receives the recent conversation, her personality prompt, and the profile details (opt-in status, title, limits, notes) of the recent speakers each time she replies.
- Giphy receives only search words (for example a reaction phrase or a kink-flavored term for a category).
- RedGifs (if enabled) receives your API credentials and the search term for the requested category. No member information is sent.

**Deleting data.** `/forgetme` deletes a member's stored profile. Mods can remove GIF links with `/gifremove`. To wipe everything, delete `vex.db`. Make sure your server rules explain what the bot stores.

## Customizing her

- **Personality:** edit the `PERSONA` text in `bot.py`. Everything about her tone, lines she holds and GIF habits is in that prompt.
- **Moods:** edit the `MOODS` dictionary. The `/mood` choices update automatically.
- **Safeword:** change `STOP_WORD`, then check that the wording in `PERSONA` and the confirmation messages still match.
- **Name:** set `BOT_NAME` in `.env`.
- **Frequency of GIFs and length of replies:** adjust the GIF guidance in `PERSONA` and `max_tokens` in `generate_reply`.
- **Cost:** each reply is one Claude API call, so usage scales with chat volume. Use `CLAUDE_MODEL` to pick a cheaper or stronger model.

## Known limits

- **Age is self-attested.** `/optin` asks members to confirm they are 18+, but the bot cannot verify it. Your server's age gate and moderators carry that responsibility.
- **AI can slip.** She follows her rules closely, but a language model can occasionally break character or misjudge a situation. Moderators should stay present and be ready to step in.
- **Safewords outside a scene.** Outside roleplay, safewords are code-enforced only when the message mentions her or replies to her. Otherwise they depend on her noticing them in conversation.
- **Automatic GIFs are not human-reviewed.** See the GIFs section. The RedGifs integration follows RedGifs' public API documentation but I could not test it against the live service, so check the console on first run.
- **Short-term memory.** Her conversation memory is 24 messages per channel and resets on restart.
- **Text only.** She cannot see images or GIFs members post.
- **Single server.** The channel lock and library are designed for one server.
- **Not a medical or legal professional.** Her safety guidance is general information.

## Troubleshooting

| Problem | Likely fix |
| --- | --- |
| She never replies | Check `ALLOWED_CHANNEL_IDS`, that Message Content Intent is on, and that she has View Channel, Send Messages and Read Message History in that channel. Remember she needs an @mention or reply unless the channel is in `CHAT_CHANNEL_IDS` or a scene is running |
| "Come find me in the roleplay channel" | The command was used outside the allowed channel |
| She won't do kink play | The channel is not marked Age-Restricted, you are in a thread, or the member has not run `/optin` |
| Slash commands missing | They sync on startup and can take a while to appear. Restart Discord, and confirm the bot was invited with the `applications.commands` scope |
| "Run `/optin` first" | Opt in first, in the roleplay channel |
| GIF doesn't show | Check `GIPHY_API_KEY`. For library links, use direct `.gif`, `.mp4` or `.webm` links and make sure the link still works |
| "My brain just glitched" | The Anthropic API returned an error. Check the key, billing and rate limits in the console output |
| `/gifadd`, `/gifblock` say mods only | The member needs the Manage Server permission |
| No automatic kink GIFs | Check that the member is opted in, the channel is age-restricted, and at least one source is configured. With no RedGifs credentials and no matching category, only Giphy and the library are used |
| Console says RedGifs token request failed | Check `REDGIFS_CLIENT_ID` and `REDGIFS_CLIENT_SECRET`. A 401 means an unknown client ID and a 403 means the client is disabled, in which case contact RedGifs |
| Console says no 'verified' flag | RedGifs' response format differs from what the bot expects. It refuses to post rather than skip the verified check. Tell me what the response looks like and I'll adjust |
