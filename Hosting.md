# Requirements

- [Luvit](https://luvit.io/install.html) (Add to your path/bin)
- SQLite3 (for Linux hosts): `sudo apt install sqlite3 libsqlite3-dev`

# Setup

- Clone the repository [via your browser](https://github.com/kinglalu/Mr.Grape/archive/refs/heads/main.zip) or CLI: `git clone https://github.com/kinglalu/Mr.Grape.git`

In `/config.lua`:

- Replace `apod-key` with your APOD API key from https://api.nasa.gov
- Replace `wolfram-key` with your WolframAlpha API key from https://products.wolframalpha.com/api
- Replace `bot-token` with your Discord bot token from https://discord.com/developers/applications

# Running

1. Enter the repository in command prompt
2. Start the bot: `luvit main`