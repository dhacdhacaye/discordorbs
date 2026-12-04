# OrbsBot

> **Safety notice:** Do not run this project as it currently stands. The code asks for a Discord **user token** (secret account-access credentials) and includes automated quest actions and a game-process spoofer. Sharing your token or entering it into untrusted scripts can put your account at risk. The code does not provide adequate safeguards for protecting that credential.

## What's included

- `bot.py` — a Discord bot with the `/orbsbadge` slash command.
- `discord_orbs_badge.py` — a command-line program that interacts with the Discord API and includes farming, throwing, and game-process spoofing features.
- `.env.example` — sample setting names. **Do not put a real token in this file.**

## Requirements

- Python 3.9 or newer.
- `discord.py` 2.x for `bot.py` (the project uses Discord slash-command APIs).
- The standalone `discord_orbs_badge.py` script uses Python's standard library and does not need a third-party package.

These are the code's package requirements only; they are not a recommendation to run this project. See the safety notice above before handling any credentials.
## How to use

Run instructions are intentionally not included: the command-line script accepts a Discord user token and automates actions on your account. Never paste your token into Discord messages, screenshots, or a `.env` file committed to GitHub. If you have already entered your token, revoke or reset it immediately through Discord's official account settings.

For a legitimate bot, rebuild the project using only an official Discord Bot Token managed through the [Discord Developer Portal](https://discord.com/developers/applications), with clear authorization and the official Discord API. Remove user-token login, quest farming, and the spoofer before sharing it.


### Safe bot-token placeholder

For a properly rebuilt bot that uses Discord's official bot account flow, keep the bot token in a local `.env` file and never publish that file:

```env
DISCORD_BOT_TOKEN=PASTE_YOUR_BOT_TOKEN_HERE
```

This is only a placeholder example; it is **not** a Discord user token. Do not enter a user token in this project or share either kind of real token in chat, screenshots, or public repositories. The current project also requests a user token for its account actions, so adding a bot token alone does not make those features safe to run.
## Contact

The archive did not include the owner's name or contact links. Replace the placeholders below with your actual links:

- **Discord:** [https://discord.gg/8hxrEwQyJ4]
- **GitHub:** [https://github.com/dhacdhacaye]

Do not publish an email address or contact link unless you want it to be public.


