

# InlineBot

## Description
InlineBot is a lightweight PHP script that demonstrates how to build a Telegram bot with support for inline queries, callback buttons, and standard message handling. It processes webhook updates, handles different event types, and returns interactive responses using the Telegram Bot API and cURL.

## Features
- **Message Handling**: Responds to user messages with inline keyboard buttons.
- **Callback Queries**: Processes button clicks and shows alert/non-alert notifications based on callback data.
- **Inline Queries**: Returns custom photo results with captions and inline link keyboards when the bot is used in inline mode.
- **Update Logging**: Automatically saves incoming webhook payloads to `a.txt` for debugging.

## Requirements
- PHP 5.5 or higher
- `cURL` extension enabled
- A web server (Apache, Nginx, etc.) capable of receiving HTTPS webhooks
- A valid Telegram Bot API Token

## Installation
1. Clone the repository or download the source code:
   ```bash
   git clone https://github.com/amirfrd/inlinebot.git
   cd inlinebot
   ```
2. Upload the `index.php` file to your web server's public directory.
3. Open `index.php` and replace the hardcoded `API_KEY` constant with your own Telegram Bot Token.
4. Ensure the directory has write permissions (required for `a.txt` logging) and that the script is accessible via a public HTTPS URL.

## Usage
### Configure Webhook
This script expects updates via Telegram Webhooks. Configure your bot to send updates to your server using BotFather (`/setwebhook`) or the API:
```
https://api.telegram.org/bot<YOUR_TOKEN>/setWebhook?url=https://your-domain.com/path/to/index.php
```
*(Replace the URL with the actual public address where `index.php` is hosted.)*

### Testing the Bot
- **Messages**: Send any message to the bot. It will reply with two inline buttons (`callback1` and `callback2`). Clicking them triggers callback responses.
- **Inline Mode**: Type `@YourBotName` in any chat (if inline mode is enabled for your bot) to trigger inline photo results with custom captions and link buttons.
- **Debugging**: Check the `a.txt` file in the script's directory to view the raw JSON updates received from Telegram.

## Security Note
⚠️ The provided code contains a hardcoded API token. **Never commit real tokens to public repositories.** Always replace the `API_KEY` with your own token and consider using environment variables or a separate configuration file for production. Additionally, remove or secure the `a.txt` logging feature in production to prevent sensitive data exposure.
