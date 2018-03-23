1. In Telegram, send a private message to @BotFather (NOT to be confused with TheBotFather ​channel)
    * Once there type “/​newbot” ​to create a bot. Answer the questions ​by typing answers and pressing enter.
    * You will receive a message ​containing your bot token.
2. Start a chat with your bot's name (for example ​@MyTPBot) and press start button ​

3. Start another ​chat with https://t.me/MyTelegramID_bot.
    * If that doesn't work, try a chat with https://​telegram.me/​id_chatbot
    * or paste @id_chatbot into a telegram chat and click it. It should open the chat id bot in a new chat.
    * or send a message to: @userinfobot with content: /start
    * Finally, here is a link to a page https://ebotstore.de/bot/mytelegramidbot-telegram with a couple more ID chatbots for telegram that you can click if the above doesn't get a valid response.

4. Edit config.json ​and set:

```
{
  "telegram": {
      "token": "your bot token", // eg: "123456789:ABcdEFghIJklMNopQRstUVwxYZ123456789"
      "chatID": 123456789
  }
}
```

5. Stop and restart Binance Duster.