[README.md](https://github.com/user-attachments/files/35535711/README.md)
# Vex: a dominant, sassy Discord chat bot


Vex is an extroverted, sarcastic, flirty, combative (in a fun way) dominant who lives in one channel of an 18+ BDSM/kink Discord server. She chats, roleplays, roasts, hands out aftercare, and posts GIFs. She is powered by Claude (Anthropic API) and has a built-in consent system.

She keeps things charged and suggestive, never graphic or explicit.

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

