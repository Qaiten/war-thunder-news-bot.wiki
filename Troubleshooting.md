## Troubleshooting

### Bot Fails to Start  
If the bot does not start, try the following steps:  
1. Ensure you have Python installed (preferably Python 3.10+).  
2. Check that all dependencies are installed by running:  
   ```sh
   pip install -r requirements.txt


### Bot Doesn't Post News
- Ensure the bot has `Send Messages` and `Embed Links` permissions in the designated channel.  
- Check that the `.env` file contains the correct bot token.  
- Make sure the bot is running and connected to Discord.  

### Bot Closes Immediately
Run the script in a terminal to see error messages:

```sh
python WTNewsCheck.py
