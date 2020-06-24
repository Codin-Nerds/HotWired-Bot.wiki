Welcome to the HotWired-Bot Setup wiki!
======================================

We're gonna walk you through the setup for the bot.

This project requires **Python version of 3.7 or above**. Python 2.x not supported yet, We'll be adding it soon. Be sure to have Python >3.7 Installed on your local system.

This project makes use of various tokens from different source, and they are used in a `.env` file. They are given below.

.ENV File Structure
-------------------
```
BOT_TOKEN="Your discord bot token here"
WOLFRAM_APPID="wolfram appid here"
SCRAPESTACK="scrapestack token here"
```

Getting the Discord bot token
-----------------------------
### 1. Go to the Discord Developer Portal

Your first step is to browse over to the Discord Developer Portal: [https://discordapp.com/developers/applications/](https://discordapp.com/developers/applications/)

This portal shows all of your applications and bots.

If you already have a bot created, click it in the list. If you don’t have any discord bots, click the “New Application” button.

### 2. Give Your Bot a Name

Here you’ll be prompted to give your application (bot) a name.

You’re likely making a Discord Bot here, or you need your token for a Discord Bot. If this is true, then think about what you want your bot to be named and enter it here.

### 3. Bring Your Bot to Life With an Icon and Description

Awesome! You’ve created your very first Discord Application! The only thing left is to bring your bot to life by giving it a description and an icon…

The best size for your bot’s icon is 1024×1024 pixels, but you can go lower and achieve quality results. I personally go with 512×512 most of the time (based on the icons I choose).

IconFinder has a huge collection of amazing icons.
They have a library of free icons: [https://www.iconfinder.com/free_icons](https://www.iconfinder.com/free_icons)

### 4. Retrieve Your Token

Your next step is to go over the menu on the left side of the screen and click “Bot”. It’s the icon that looks like a little puzzle piece.
Now you want to click the blue “Add Bot” button, Click the “Yes, do it!” button…

You’ll see a green message, “A wild bot has appeared!”

You’ll also see a “Token” and a blue link you can click called “Click to Reveal Token”
As soon as you click this link, your token will be revealed…
And that’s it! You have your token!

A natural next step, however, is to add your bot into your Discord Server.

### 5. Add Your Bot to a Discord Server

In order to add your bot to your Discord Server, you’ll need to navigate back to the **“OAuth2” tab.**
Once there, scroll down to the “Oauth2 URL Generator” section. In the **“Scopes” section**, you’ll want to select the **“bot” checkbox.**

You’ll notice that a URL appeared as soon as you clicked “bot” — this will be your URL for adding your bot to a server.
But we’re not quite there yet!

Scroll down some more to the **“Bot Permissions” section**. This is where you choose what permissions to give your bot, and what it can and can’t do.

Click the blue **“Copy” button on the right side**. This is the URL you’ll navigate to in order to add your bot to a server.

Go to that URL and you’ll see a page that looks sort of like this (see below). Here you’ll want to select the server you’re adding your bot to, double-check the permissions you’re giving your bot, and then continue to the next step.

You’ll likely get an **“I’m not a robot” captcha message on the next screen**. Solve the captcha and continue.

Wolfram Token
------------
The wolfram alpha Engine requires you to create an Account, and Go to the [developers portal](https://products.wolframalpha.com/api/) and create a api access, And get the Token, when creating a new app.

Scrapestack Token
-----------------
The Scrapestack developer API Access key can be obtained after registering a new account [here](https://scrapestack.com/)