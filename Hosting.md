# Prerequisites

- Clone the repository [via your browser](https://github.com/kinglalu/Mr.Grape/archive/refs/heads/main.zip) or CLI: `git clone https://github.com/kinglalu/Mr.Grape.git`

## Linux:

- Luvit: `sudo apt install lua-luv`
- [Luvit](https://luvit.io/install.html) ([Add to your system path](https://docs.microsoft.com/en-us/previous-versions/office/developer/sharepoint-2010/ee537574(v=office.14)#to-add-a-path-to-the-path-environment-variable))
- Youtube Downloader: `sudo apt install yt-dlp`
- Sodium and Opus: `sudo apt install libsodium libopus`
- SQLite3: `sudo apt install sqlite3 libsqlite3-dev`

## Windows:

- [Luvit](https://luvit.io/install.html)
- [Pre-built Sodium and Opus binaries](https://dsharpplus.github.io/natives/index.html)
- ~~SQLite3~~ Preincluded in source.

### Add all binaries to your system path.

1. Open Windows Start Menu. 
2. Type in "Edit the system environment variables"
3. Select the first result.
4. On the bottom, select "Environment Variables..."
5. On User variables, scroll down to "Path"
6. Click on path then select the edit button.
7. Select a blank entry and write the location to your binaries to add to the system path.
8. Press OK on every dialog you opened.

# Setup

In `/config.lua`:

- Replace `apod-key` with your APOD API key from https://api.nasa.gov
- Replace `wolfram-key` with your WolframAlpha API key from https://products.wolframalpha.com/api
- Replace `bot-token` with your Discord bot token from https://discord.com/developers/applications

# Running

1. Enter the repository in command prompt
2. Start the bot: `luvit main`
3. If you have [pm2](https://www.npmjs.com/package/pm2), then do `pm2 start grape.sh`