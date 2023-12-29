# Streamer Game Alerts Discord Bot

A Discord bot that sends you a DM when a Twitch streamer goes live with a game you chose.

## Commands

| Command | Description |
| --- | --- |
| `!tsga list [streamer]` | List your watched streamers and games, or the games for one streamer |
| `!tsga watch <streamer> <game>` | Get notified when the streamer streams the game |
| `!tsga unwatch [streamer] [game]` | Stop watching one game, one streamer, or everything |
| `!tsga help` | Show the command list |

## Setup

Requires Python 3.10+.

```bash
pip install -r requirements.txt
```

Set these environment variables:

- `TWITCH_ID`, `TWITCH_SECRET`: from the [Twitch Developer Console](https://dev.twitch.tv/console/apps)
- `DISCORD_TOKEN`: from the [Discord Developer Portal](https://discord.com/developers/applications). The bot needs the Message Content intent enabled.

## Run

```bash
python main.py [update_interval_seconds]   # default 30
```

Data is stored in `data.db` (SQLite) in the working directory.

Tests: `python tests.py`
