# Welcome to the WarThunder News Bot wiki!

## Overview
The War Thunder News Bot is a Discord bot designed to fetch and post the latest news updates from the official War Thunder website. It is useful for Discord communities that want to stay updated on game announcements, patch notes, and other news without manually checking the website.

The bot automatically scrapes the news from the [War Thunder news page](https://warthunder.com/en/news/) and posts updates in a designated Discord channel.

## Features
Automatic News Fetching: Scrapes the latest War Thunder news and checks for updates every 10 minutes.
Discord Integration: Posts news updates in a specified Discord channel.
Custom Embed Messages: Formats news posts with an embed that includes the title, description, image, and link.
Configurable Channel: Allows users to specify which channel the news should be posted in.
Environment Variable Support: Securely stores the bot token using a .env file.


## Dependencies
| Dependency       | Version | Description                                      |
|-----------------|---------|--------------------------------------------------|
| `discord.py`    | Latest  | Required for Discord bot functionality.         |
| `requests`      | Latest  | Fetches the HTML content of the War Thunder news page. |
| `beautifulsoup4` | Latest  | Parses the War Thunder news page and extracts relevant data. |
| `python-dotenv` | Latest  | Loads environment variables from a `.env` file.  |


