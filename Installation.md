# Installation
If you want to host by yourself follow these steps

## 1. Discord Bot Account
### 1.1. Create a bot
You will need to create a bot application to interact with the Discord API. Head over to the [applications page](https://discord.com/developers/applications/). Log in - if you're not already - and click on `New Application`. Give it a name and click `Confirm` to register your bot.

A new screen should pop up. Navigate to the `Bot` section and click on `Add Bot`.

### 1.2. Obtain a token
After this, a dashboard for your bot will open. Now you can give your bot a profile picture. Then copy the token and save it.

*Make sure to keep this token private, since anyone who has it can control your bot and potentially cause malicious damage.*

### 1.3. Get an invite link
To obtain an invite token copy the client id from the `OAuth2` tab and replace the following placeholder

`https://discord.com/oauth2/authorize?client_id=`put clientid here`&permissions=285238353&scope=bot`

***IMPORTANT:** Invite the bot only when it is running, otherwise the channels will not be created*
## 2. MySQL Database
To use the bot you'll need an MySQL Database with an structure like [this](https://github.com/Kaufisch/custom-channel-bot/blob/master/custom_channel.sql)
## 3. Setup the Bot
1. Downlaod the jar file from [Releases](https://github.com/Kaufisch/custom-channel-bot/releases/)
2. Install `Java JRE 14` on the machine on which you want to run the bot
3. Create a new directory and place the .jar inside it
4. Create a file named `config.json` and paste [this into it](https://github.com/Kaufisch/custom-channel-bot/blob/master/config.json.example)
5. Fill in the bot token and the database credentials
6. Now you can run the bot by executing `java -jar custom-channel-bot-1.0.jar`
7. When the bot runs you can invite it to your guild by using the previously made invite link


