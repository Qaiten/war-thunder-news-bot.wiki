## 1. Fetching News
The bot scrapes the War Thunder news page using requests and BeautifulSoup. It looks for the latest article, extracting:
- Title
- Description
- Thumbnail Image
- Article Link

## 2. Checking for Updates
The bot compares the latest news title with the last recorded news post stored in data/last_news.json. If the news is new, it updates the file and posts it to Discord.

## 3. Posting to Discord
The bot sends an embed message to the configured Discord channel, ensuring a well-formatted and visually appealing news update.