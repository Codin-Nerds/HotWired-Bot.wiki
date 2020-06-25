HotWired-Bot Setup
======================================

This guide explains how to get the bot running on your own.

## Making a Discord Bot Application

1. Create bot on Discord's [bot portal](https://discord.com/developers/applications/)
2. Make a **New Application**
3. Go to **Bot** settings and click on **Add Bot**
4. You will find your bot **TOKEN** there, it is important that you save it
5. Go to **OAuth2** and click bot, then add Administrator permissions (or some specific permissions as needed)
6. You can follow the link that will appear to add the bot to your discord server

## Getting the bot to run

1. Install Python, the project is currently running on version: **3.8** (or above).
2. Install **Pipenv** (virtual environment manager for python which we use) `pip install pipenv`
3. Clone the repository using [`git`](https://git-scm.com/), or [**fork**](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) it, if you want to contribute.
4. Create `.env` file and set it up according to **Environmental Variables** section
5. Download all packages and sync your virtual enviroment
    * Use `pipenv lock` to build the requirements and resolve the dependencies
    * Use `pipenv sync` to install the dependencies from **`Pipfile.lock`**
6. Run the virtual environment with `pipenv shell`
7. Start the [**`main.py`**](https://github.com/The-Codin-Hole/HotWired-Bot/blob/master/main.py) using `python main.py`

## Environmental Variables

Our environmental variables are defined in `.env` file which is loaded automatically by pipenv.<br>
Make sure to keep this file a secret because it does contain sensitive information like your bot token.<br>
Make sure to include all necessary values in there. These values are:

```
BOT_TOKEN="Your discord bot token here"
WOLFRAM_APPID="wolfram appid here"
```

Bot Token
---------
Obtaining bot token was already explained in **Making a Discord Bot Application** make sure to copy it and paste it into the `.env` file, it's what's telling `discord.py` which bot should be activated.

Wolfram Token
------------
The wolfram alpha Engine requires you to create an Account, and Go to the [developers portal](https://products.wolframalpha.com/api/) and create API access, And get the Token when creating a new app.