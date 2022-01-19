# Discord
_Official documentation [here](https://support.discord.com/hc/en-us/articles/228383668-Utiliser-les-Webhooks)._
## How to create your webhook token ?
+ Edit your channel (you must have the right)
+ Go in the integration section
+ New Webhook, copy url and paste it in Discord section in the config file

# Telegram
## How to get Token and chatID for Telegram notifier

_Official documentation [here](https://core.telegram.org/bots#6-botfather)._

### How to create your bot ?

+ Speak to [@botfather](https://t.me/BotFather) and type `/start`
+ Type `/newbot` and give a name to your bot
+ Save the API token in `TOKEN` in your configuration file

### How to generate chatID ?

+ Speak to [@cid_bot](https://t.me/cid_bot) and type `/start` or invite him in the wanted conversation.
+ Type `chatid` to get your chatID
+ Save it in the `CHATID` in your configuration file

### How to send a message ?

The API use is [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) due to its simplicity.
For example to send a message using this API, you need the *token* and the *chatID* generated previously and this kind of code:

```
import telegram

bot = telegram.Bot(token)
bot.send_message(chatID, 'This is a message send with "python-telegram-bot"!!')
```

You can find the implementation in `notifications.py`.