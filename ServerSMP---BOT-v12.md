# ServerSMP - BOT

This is a discord bot, that has a lot of stuff in it like meme's, economy, admin, extra, etc.

![banner](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/web/assets/banner-bot.png?raw=true)

# Setup
The bot has setup for `Local`, `Heroku`, `Glitch`, `Replit` and maybe `Docker`. But also I do host the bot if you want to `Invite` it?

## Local
1. So start by downloading it, then extract it.
2. Find the file names `.env.schema` then rename it to `.env`, then configure that.
3. Open cmd and use `cd` to go to the directory.
4. Then do `npm i` to install all the required stuff.
5. After do `npm start` and the bot starts.

## Heroku
This clone's the project to [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Prince527GitHub/ServerSMP/tree/ServerSMP-BOT-(v12)).

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Prince527GitHub/ServerSMP/tree/ServerSMP-BOT-(v12))

## Glitch (it is from ```Disc 11 by Zhycorp```)
You can still use Glitch and keep it online in this project.

1. Go to [glitch.com](https://glitch.com) and make an account
2. Click **New Project**, and then **Import from GitHub**
3. Please specify the field with `https://github.com/Prince527GitHub/ServerSMP-BOT/`, then wait for a while
4. Find the file names `.env.schema` then rename it to `.env`, let's configure that
5. Get your bot token at [Discord developer portal](https://discord.com/developers/applications) then invite it to your server, and fill the bot prefix with anything you want
6. Look at the file named `.env.exsemple` then fill the stuff that it needs in `.env`
7. After that, go to **Tools** > **Terminal** type `refresh`
8. Close **Terminal** tab, then open **Tools** > **Logs**, wait for a while
9. The bot should start a website copy it, then to make it stay online, please watch [this video](https://youtu.be/K2nqthN1xKQ?t=551) carefully.

Your bot is online, and ready to use!

## Docker
This may work on docker, but idk how.

## Replit (From `Discord.py Music Bot`)
So just so you know this bot is more then 500MB, so you need the hacker plan on replit to use this bot on there.

### Pre-Setup

If you don't already have a discord bot, click [here](https://discordapp.com/developers/), accept any prompts then click "New Application" at the top right of the screen.  Enter the name of your bot then click accept.  Click on Bot from the panel from the left, then click "Add Bot."  When the prompt appears, click "Yes, do it!"

![Left panel](https://i.imgur.com/hECJYWK.png)

Then, click copy under token to get your bot's token. Your bot's icon can also be changed by uploading an image.

![Bot token area](https://i.imgur.com/da0ktMC.png)

### Setup
Look at the file `.env.exsemple` then copy the main stuff of that so like `TOKEN`, then follow [this video](https://youtu.be/BKlv__1OoGc) by Imagine Gaming Play.

### Uptime

All you have to do to keep your bot up is setup something to ping the site your bot made every 5 minutes or so.

Go to [uptimerobot.com](https://uptimerobot.com/) and create an accout if you dont have one.  After verifying your account, click "Add New Monitor".

+ For Monitor Type select "HTTP(s)"
+ In Friendly Name put the name of your bot
+ For your url, put the url of the website made for your repl.
+ Select any alert contacts you want, then click "Create Monitor"

![Uptime robot example](https://i.imgur.com/Qd9LXEy.png)

Your bot should now be good to go, with near 100% uptime.

## Invite
So ya I do host the bot if you want to invite it.

[Invite](https://discord.com/oauth2/authorize?client_id=778409873573412874&permissions=66579782&scope=bot)
[Dashboard](https://serversmp.botdash.pro/)

# Code snippets
Here are snippet for an example command for vscode, atom and sublime text!

## VsCode
```
{
	"!djs": {
		"prefix": "!djs",
		"body": [
			"const { Client, Message, MessageEmbed } = require('discord.js');\r",
			"\r",
			"module.exports = {\r",
			"    name: '', // name EX: command-toggle\r",
			"    category : '', // category (folder name) EX: extra\r",
			"    usage: '', // how to use it EX: [true|false]\r",
			"    aliases : [], // aliases EX: ['ct','c-t']\r",
			"    description : \"\", // description EX: toggle comannds\r",
			"    userPermission: [], // the required user perms EX: [\"MANANAGE_ROLES\"]\r",
			"    botPermission: [], // the required bot perms EX: [\"MANANAGE_ROLES\"]",
			"    userPremium: , // is the command user premium EX: false\r",
			"    guildPremium: , // is the command guild premium EX: false\r",
			"    cooldown: , // cooldown for command (remove if not used) EX: 0\r",
			"    owner: , // if command can only be used by owner EX: false\r",
			"    /** \r",
			"     * @param {Client} client \r",
			"     * @param {Message} message \r",
			"     * @param {String[]} args \r",
			"     */\r",
			"    run: async(client, message, args) => {\r",
			"\r",
			"    }\r",
			"}"
		],
		"description": "[djs]"
	}
}
```

## Atom
```
'.source.js':
  'Snippet Name':
    'prefix': '!djs'
    'body': """
const { MessageEmbed, Message, Client } = require('discord.js');

module.exports = {
    name: '', // name EX: command-toggle
    category : '', // category (folder name) EX: extra
    usage: '', // how to use it EX: [true|false]
    aliases : [], // aliases EX: ['ct','c-t']
    description : "", // description EX: toggle comannds
    userPermission: [], // the required user perms EX: ["MANANAGE_ROLES"]
    botPermission: [], // the required bot perms EX: ["MANANAGE_ROLES"]
    userPremium: , // is the command user premium EX: false
    guildPremium: , // is the command guild premium EX: false
    cooldown: , // cooldown for command (remove if not used) EX: 0
    owner: , // if command can only be used by owner EX: false

    /**
    * @param {Client} client
    * @param {Message} message
    * @param {String[]} args
    */
    run: async(client, message, args) => {

    }
  }
        """
```

## Sublime text
```
<snippet>
  <content><![CDATA[
const { MessageEmbed, Message, Client } = require('discord.js');

module.exports = {
    name: '', // name EX: command-toggle
    category : '', // category (folder name) EX: extra
    usage: '', // how to use it EX: [true|false]
    aliases : [], // aliases EX: ['ct','c-t']
    description : "", // description EX: toggle comannds
    userPermission: [], // the required user perms EX: ["MANANAGE_ROLES"]
    botPermission: [], // the required bot perms EX: ["MANANAGE_ROLES"]
    userPremium: , // is the command user premium EX: false
    guildPremium: , // is the command guild premium EX: false
    cooldown: , // cooldown for command (remove if not used) EX: 0
    owner: , // if command can only be used by owner EX: false

    /**
    * @param {Client} client
    * @param {Message} message
    * @param {String[]} args
    */
    run: async(client, message, args) => {

    }
  }
]]></content>
  <tabTrigger>!djs</tabTrigger>
  <description>Ya the command snippet</description>
  <!-- Optional: Set a scope to limit where the snippet will trigger -->
  <!-- <scope >source.python</scope > -->
</snippet>
```

## Other text editors
If they support snippets you can make one for it here is an example of a command.
```
const { MessageEmbed, Message, Client } = require('discord.js');

module.exports = {
    name: '', // name EX: command-toggle
    category : '', // category (folder name) EX: extra
    usage: '', // how to use it EX: [true|false]
    aliases : [], // aliases EX: ['ct','c-t']
    description : "", // description EX: toggle comannds
    userPermission: [], // the required user perms EX: ["MANANAGE_ROLES"]
    botPermission: [], // the required bot perms EX: ["MANANAGE_ROLES"]
    userPremium: , // is the command user premium EX: false
    guildPremium: , // is the command guild premium EX: false
    cooldown: , // cooldown for command (remove if not used) EX: 0
    owner: , // if command can only be used by owner EX: false

    /**
    * @param {Client} client
    * @param {Message} message
    * @param {String[]} args
    */
    run: async(client, message, args) => {

    }
  }
```