### Getting Started
Lets just run through a couple of requirements before we begin, This page will be written assuming SupportBot is hosted locally.
* Install NodeJS (LTS Recommended)
* Download SupportBot from [MC-Market](https://www.mc-market.org/resources/8940/) or [Revenact](https://revenact.io/resources/supportbot-1-support-system-for-discord.27/)

### Creating an Application
Ok so once you have downloaded the resource, Quickly open up that thing called a tab in your browser and go to the following URL to [Create an Application](https://discordapp.com/developers/applications/). On that page, you need to sign in with your discord account and then create an application and then head into your application and on the sidebar click on Bot and Add Bot which will make your application a bot. Now once you have done that you can get your bot's token. Copy the token and keep it somewhere safe. Never share your token even if it's someone who trust so much, Never share your token! Thats how we create an application/bot.

### Invitation to the Bot
So we have now created a discord application we need to invite the bot otherwise it's useless or shall we say serverless. Remaining on your application head over to the OAuth page from the sidebar, tick the option "Bot" and scroll down a little and tick some permissions, "ADMINISTRATOR" is recommended. Now you should see a link, copy that link into your browser and follow the steps to invite the bot to your server.

### Configuration
Ok, so we have no created the bot, invited the bot and downloaded SupportBot. I think we are ready to get this show on the read. Now we need to extract the files for SupportBot somewhere on your machine and open up the ``SupportBot-config.yml``. At the top of the file you will see "Token": "Bot_Token_Here". This is where you will need to place your bot token. The configuration file is basically everything you need to set up the bot how you like it. So take a few minutes to go through that file and customize it how you like.

### Installing Node Modules
Ok so now before we can start the bot we need to install the required node modules. Please make sure you have downloaded NodeJS or this will not work. Now open up the terminal/command prompt and go to the directory of where your version of SupportBot is located. Now install the following with ``npm install`` if the package.json doesn't exist you will need to install manually with ``npm install discord.js --save`` & ``npm install js-yaml``. Now once they are installed don't close the current terminal session.

### Starting the Bot
Nearly done! We just need to get the bot online. In the command prompt/terminal simply enter the following command which will start up the bot. ``node index.js``
