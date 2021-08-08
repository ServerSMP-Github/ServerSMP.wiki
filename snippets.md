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