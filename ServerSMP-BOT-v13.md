### This Github wiki for the bot is depricated, for the new repo go [here](https://github.com/Prince527GitHub/ServerSMP-BOT/wiki)

# ServerSMP - BOT

This is a discord bot, that has a lot of stuff in it like meme's, economy, admin, extra, etc.

![banner](https://github.com/Prince527GitHub/ServerSMP/blob/ServerSMP-Web/assets/image/banner/banner-bot.png?raw=true)

# Setup
The bot has setup for `Local`, `Heroku`, `Glitch`, `Replit` and maybe `Docker`. But also I do host the bot if you want to `Invite` it?

## Local
1. So start by downloading it, then extract it.
2. Find the file names `.env.schema` then rename it to `.env`, then configure that.
3. Open cmd and use `cd` to go to the directory.
4. Then do `npm i` to install all the required stuff.
5. After do `npm start` and the bot starts.

## Heroku
This clone's the project to [heroku](https://heroku.com/).

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Prince527GitHub/ServerSMP/tree/ServerSMP-BOT-(v13))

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
So just so you know this bot is more then `500MB`, so you need the `hacker plan` on replit to use this bot on there.

### Pre-Setup

If you don't already have a discord bot, click [here](https://discordapp.com/developers/), accept any prompts then click "New Application" at the top right of the screen.  Enter the name of your bot then click accept.  Click on Bot from the panel from the left, then click "Add Bot."  When the prompt appears, click "Yes, do it!"

![Left panel](https://i.imgur.com/hECJYWK.png)

Then, click copy under token to get your bot's token. Your bot's icon can also be changed by uploading an image.

![Bot token area](https://i.imgur.com/da0ktMC.png)

### Setup
Look at the file `.env.exsemple` then copy the main stuff of that so like `TOKEN`, then follow [this video](https://youtu.be/BKlv__1OoGc) by Imagine Gaming Play.

### Uptime

All you have to do to keep your bot up is setup something to ping the site your bot made every 5 minutes or so. But because you paid you can just change a setting to allways run the replit.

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

# Config

### TOKEN
> Your Discord bot's token. **(options: `your-bots-token`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/token.md)

### PREFIX
> Your bot's prefix. **(options: `your-bots-prefix`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/prefix.md)

### MONGO
> Your mongodb url. **(options: `your-mongodb-url`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/mongo.md)

### PORT
> Port for the webserver. **(options: `port`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/port.md)

### DISTOKEN
> Your disbot token. **(options: `your-disbot-token`, `false`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/distoken.md)

### OWNER
> Owners ids, you can have more then one. **(options: `discord-user-ids`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/owner.md)

### STATUS TYPE
> What type of status does the bot use? **(options: `playing`, `listening`, or `watching`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/status%20type.md)

### STATUS
> What status does the bot display. **(options: `what-ever-you-want`) (available variables: `{guildsCount}`, `{usersCount}`, `{botPrefix}` and `{channelsCount}`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/status.md)

### OSU API
> Your osu api key. **(options: `your-osu-key`, `false`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/osu%20api.md)

### REPORT
> How you want reports to be sent. **(options: [ *{ `USER`, `SERVER` }*, *{ `user-id`, `channel-id` }* ] )** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/report.md)

### FORTNITE TRACKER
> Your fortnite tracker api key. **(options: `your-api-key`, `false`)** [Link](https://github.com/Prince527GitHub/ServerSMP-BOT/blob/wiki/ServerSMP%20-%20BOT/fortnite%20tracker.md)

# Config Exsemple

```
TOKEN=Njk1NjY0ODU4NDA1Nzk3ODg4.dQw4w9WgXcQ.TmV2ZXIgZ29ubmEgZ2l2ZSB5b3UgdXA
# Your Discord bot's token (options: your-bots-token)

PREFIX=-
# Your bot's prefix (options: your-bots-prefix)

MONGO=mongodb+srv://Useranme:Passwword@Database.glgvl.mongodb.net/Data
# Your mongodb url (options: your-mongodb-url)

PORT=8080
# Port for the webserver (options: port)

DISTOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# Your disbot token (options: your-disbot-token, false)

OWNER=364105797162237952, 424269868209143808, 488363709992009728
# Owners ids, you can have more then one. (options: discord-user-ids)

STATUS_TYPE=watching
# What type of status does the bot use? (options: playing, listening, or watching)

STATUS=DiamondGolurk on youtube.com
# What status does the bot display (options: what-ever-you-want) (available variables: {guildsCount}, {usersCount} and {channelsCount})

OSU_API=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# Your osu api key (options: your-osu-key, false)

REPORT=USER, 364105797162237952
# How you want reports to be sent (options: [ { USER, SERVER }, { user-id, channel-id } ] )

FORTNITE_TRACKER=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
# Your fortnite tracker api key (options: your-api-key, false)
```

# Config Schema

```
TOKEN=
PREFIX=
MONGO=
PORT=
DISTOKEN=
OWNER=
STATUS_TYPE=
STATUS=
OSU_API=
REPORT=
FORTNITE_TRACKER=
CHAT_BOT=
```

# Replit

### [**Follow this tutorial for how to create env.**](https://youtu.be/BKlv__1OoGc)

# Commands

<div class="table-responsive" style="background-color: #212529;">
<table class="table" style="background-color: #212529;">
<thead>
<tr>
<th width="20%">Command Name</th>
<th width="30%">Usage</th>
<th width="50%">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>backupcreate</td>
<td><code>no usage</code></td>
<td>Create a backup of you&#39;re server.</td>
</tr>
<tr>
<td>backupdelete</td>
<td><code>[backupID]</code></td>
<td>Delete a backup.</td>
</tr>
<tr>
<td>backupinfos</td>
<td><code>[backupID]</code></td>
<td>Get info on the backup.</td>
</tr>
<tr>
 <td>backupload</td>
<td><code>[backupID]</code></td>
<td>Load the backup of you&#39;re server.</td>
</tr>
<tr>
<td>cc-create</td>
<td><code>[name] [what it do]</code></td>
<td>Create custom commands!</td>
</tr>
<tr>
<td>cc-delete</td>
<td><code>[name of command]</code></td>
<td>Delete custom commands!</td>
</tr>
<tr>
<td>cc-list</td>
<td><code>no usage</code></td>
<td>List the custom commands!</td>
</tr>
<tr>
<td>bal</td>
<td><code>no usage</code></td>
<td>Show your bal!</td>
</tr>
<tr>
<td>daily</td>
<td><code>no usage</code></td>
<td>Daily money!</td>
</tr>
<tr>
<td>donate</td>
<td><code>[@user] [money]</code></td>
<td>Give money to users!</td>
</tr>
<tr>
<td>work</td>
<td><code>no usage</code></td>
<td>Work to get money!</td>
</tr>
<tr>
<td>8ball</td>
<td><code>[ text ]</code></td>
<td>Yep just a 8ball command</td>
</tr>
<tr>
<td>afk</td>
<td><code>[reason]</code></td>
<td>Make a afk message, so when a player mention you it will say you are
afk
and when you type a message your afk is done.</td>
</tr>
<tr>
<td>ascii</td>
<td><code>[ text ]</code></td>
<td>Change your text to ascii art.</td>
</tr>
<tr>
<td>calculator</td>
<td><code>no usage</code></td>
<td>Use a calculator in discord.</td>
</tr>
 <tr>
<td>color</td>
<td><code>no usage</code></td>
<td>Generate a random color.</td>
</tr>
<tr>
<td>dice</td>
<td><code>no usage</code></td>
<td>Roll a six-sided die.</td>
</tr>
<tr>
<td>embed-create</td>
<td><code>no usage</code></td>
<td>Create embeds!</td>
</tr>
<tr>
<td>emojify</td>
<td><code>[ text ]</code></td>
<td>Emojify some text of your choice.</td>
</tr>
<tr>
<td>fumo</td>
<td><code>no usage</code></td>
<td>Sends fumo</td>
</tr>
<tr>
<td>github</td>
<td><code>&lt;Name&gt;</code></td>
<td>Github User Account Information!</td>
</tr>
<tr>
<td>image</td>
<td><code>[search]</code></td>
<td>Search google images on discord.</td>
</tr>
<tr>
<td>instagram</td>
<td><code>[ name ]</code></td>
<td>no description</td>
</tr>
<tr>
<td>moji</td>
<td><code>no usage</code></td>
<td>A random unicode emoji.</td>
</tr>
<tr>
<td>password</td>
<td><code>[1-100]</code></td>
<td>Generate random passworld from 1 - 100 and sends it in DMs.</td>
</tr>
<tr>
<td>poll</td>
<td><code>[#channel] [what is the poll]</code></td>
<td>Admins can make polls.</td>
</tr>
<tr>
<td>reddit</td>
<td><code>[ subreddit name ]</code></td>
<td>Get info on a subreddit!</td>
</tr>
<tr>
<td>steal</td>
<td><code>[emoji] [emoji] [emoji] [emoji] [emoji]</code></td>
<td>Take emojis from other servers and add them to your server.</td>
</tr>
<tr>
<td>steam</td>
<td><code>&lt;Game Name&gt;</code></td>
<td>Searches Steam for games!</td>
</tr>
<tr>
<td>wikipedia</td>
<td><code>[serch]</code></td>
<td>Serch stuff on wikipedia!</td>
</tr>
<tr>
<td>coinflip</td>
<td><code>no usage</code></td>
<td>Flips a coin and randomly generates either heads or tails.</td>
</tr>
<tr>
<td>connectfour</td>
<td><code>[@user]</code></td>
<td>Play connectfour in discord against another user.</td>
</tr>
<tr>
<td>fortnite-stats</td>
<td><code>[username]</code></td>
<td>Fortnite user stats.</td>
</tr>
<tr>
<td>no command name</td>
<td><code>no usage</code></td>
<td>The classic hangman game in discord.</td>
</tr>
<tr>
<td>osu-user</td>
<td><code>[ username ]</code></td>
<td>Get&#39;s info on a osu user! (not the best command.)</td>
</tr>
<tr>
<td>pokemon</td>
<td><code>no usage</code></td>
<td>Show&#39;s a image of a pokemon and you guess what is it&#39;s name.
</td>
</tr>
<tr>
<td>rockpaperscissors</td>
<td><code>[@user]</code></td>
<td>Play rps in discord.</td>
</tr>
<tr>
<td>snake</td>
<td><code>no usage</code></td>
<td>You can play snake on discord.</td>
</tr>
<tr>
<td>tictactoe</td>
<td><code>[@user]</code></td>
<td>Play tictactoe against another user.</td>
</tr>
<tr>
 <td>trivia</td>
<td><code>no usage</code></td>
<td>Play a trivia game in discord.</td>
</tr>
<tr>
<td>avatar</td>
<td><code>[none | id | mention] </code></td>
<td>Returns users avatar</td>
</tr>
<tr>
<td>credit</td>
<td><code>no usage</code></td>
<td>Credit to the people that help this project.</td>
</tr>
<tr>
<td>help</td>
<td><code>no usage</code></td>
<td>List all the commands.</td>
</tr>
<tr>
<td>info</td>
<td><code>no usage</code></td>
<td>Give&#39;s some info on the bot.</td>
</tr>
<tr>
<td>no command name</td>
<td><code>[@user]</code></td>
<td>Get the possiton of join player.</td>
</tr>
<tr>
<td>memberinfo</td>
<td><code>[@user (or not)]</code></td>
<td>Show&#39;s info of you or mention user.</td>
</tr>
<tr>
<td>ping</td>
<td><code>no usage</code></td>
<td>Returns latency and API ping</td>
</tr>
<tr>
<td>server</td>
<td><code>no usage</code></td>
<td>Give&#39;s info on the server that you are on.</td>
</tr>
<tr>
<td>update</td>
<td><code>[ current | latest ]</code></td>
<td>The patch notes for this update.</td>
</tr>
<tr>
<td>badapple</td>
<td><code>no usage</code></td>
<td>Play&#39;s a gif of bad apple.</td>
</tr>
<tr>
<td>biden-tweet</td>
<td><code>[text]</code></td>
<td>Yep, you are sending a biden tweet.</td>
</tr>
<tr>
<td>cat</td>
<td><code>no usage</code></td>
<td>A random image of a cat.</td>
</tr>
<tr>
<td>deep-quotes</td>
<td><code>no usage</code></td>
<td>A kinda random deep quote.</td>
</tr>
<tr>
<td>delete</td>
<td><code>no usage</code></td>
<td>Give&#39;s a image of you getting deleted</td>
</tr>
<tr>
<td>dog</td>
<td><code>no usage</code></td>
<td>A random image of a dog.</td>
</tr>
<tr>
<td>duck</td>
<td><code>no usage</code></td>
<td>A random image of a duck.</td>
</tr>
<tr>
<td>joke</td>
<td><code>no usage</code></td>
<td>Get&#39;s a random joke.</td>
</tr>
<tr>
<td>lisapresentation</td>
<td><code>no usage</code></td>
<td>Lisa presentaition meme template.</td>
</tr>
<tr>
<td>meme</td>
<td><code>no usage</code></td>
<td>Show&#39;s a random meme from r/memes</td>
</tr>
<tr>
<td>rickroll</td>
<td><code>no usage</code></td>
<td>Plays a gif of never gonna give you up.</td>
</tr>
<tr>
<td>simplevel</td>
<td><code>no usage</code></td>
<td>Show&#39;s your simp level.</td>
</tr>
<tr>
<td>tatoo</td>
<td><code>[@user (or not)]</code></td>
<td>You/friend are the best tatoo.</td>
</tr>
<tr>
<td>thicc</td>
<td><code>[@user (or not)]</code></td>
<td>Thicc...</td>
</tr>
<tr>
<td>trash</td>
<td><code>[@user (or not)]</code></td>
 <td>Spider man say&#39;s you/friend is trash.</td>
</tr>
<tr>
<td>mc-claim</td>
<td><code>no usage</code></td>
<td>Shows instructions on how to claim your NameMC account.</td>
</tr>
<tr>
<td>mc-skin</td>
<td><code>[ mc username ]</code></td>
<td>Gets the skin of a Minecraft user.</td>
</tr>
<tr>
<td>namemc</td>
<td><code>[ mc username ]</code></td>
<td>Gets name history of a Minecraft user from the Mojang API.</td>
</tr>
<tr>
<td>namemcfr</td>
<td><code>[ mc username ]</code></td>
<td>Gets the friend list of a NameMC user.</td>
</tr>
<tr>
<td>antijoin</td>
<td><code>[on | off | list]</code></td>
<td>Turn on/off antijoin system, this helps with raids and there is
-antijoin list to see the player&#39;s that it kicked.</td>
</tr>
<tr>
<td>antivc</td>
<td><code>[@user]</code></td>
<td>Stop a user from joining vc.</td>
</tr>
<tr>
<td>ban</td>
<td><code>&lt;user&gt;</code></td>
<td>This command ban a member!</td>
</tr>
<tr>
<td>clear</td>
<td><code>[1-50]</code></td>
<td>Admins can clear messages.</td>
</tr>
<tr>
<td>kick</td>
<td><code>[@user]</code></td>
<td>Kick users.</td>
</tr>
<tr>
<td>mute</td>
<td><code>[@user]</code></td>
<td>Admins can mute users from messaging in a text channels.</td>
</tr>
<tr>
<td>nuke</td>
<td><code>no usage</code></td>
<td>This command deletes all messages in the channel it was ran in.</td>
</tr>
<tr>
 <td>remove-all-warns</td>
<td><code>[@user]</code></td>
<td>Remove all the warn from a user.</td>
</tr>
<tr>
<td>remove-warn</td>
<td><code>[@user]</code></td>
<td>Remove 1 warn from user.</td>
</tr>
<tr>
<td>un-antivc</td>
<td><code>[@user]</code></td>
<td>Let the user join vc.</td>
</tr>
<tr>
<td>unban</td>
<td><code>no usage</code></td>
<td>Unban users using commands.</td>
</tr>
<tr>
<td>unmute</td>
<td><code>[@user]</code></td>
<td>Admins can unmute users so they can talk in text channels.</td>
</tr>
<tr>
<td>warn</td>
<td><code>[@user] [reason]</code></td>
<td>Give a warn to a user.</td>
</tr>
<tr>
<td>warns</td>
<td><code>[@user]</code></td>
<td>See all the warns that a user has got.</td>
</tr>
<tr>
<td>autoplay</td>
<td><code>no usage</code></td>
<td>Stop the bot from playing a random song.</td>
</tr>
<tr>
<td>pause</td>
<td><code>no usage</code></td>
<td>Pause the music in queue.</td>
</tr>
<tr>
<td>play</td>
<td><code>[youtube video or playlist link | youtube video name]</code>
</td>
<td>Play some music.</td>
</tr>
<tr>
<td>queue</td>
<td><code>no usage</code></td>
<td>Show the current queue.</td>
</tr>
<tr>
<td>repeat</td>
<td><code>[ off | one | all ]</code></td>
<td>Repeat current track or the queue.</td>
</tr>
<tr>
 <td>resume</td>
<td><code>no usage</code></td>
<td>Resume the paused music.</td>
</tr>
<tr>
<td>skip</td>
<td><code>no usage</code></td>
<td>Skip the current music.</td>
</tr>
<tr>
<td>stop</td>
<td><code>no usage</code></td>
<td>Stop the music player.</td>
</tr>
<tr>
<td>volume</td>
<td><code>[0-100]</code></td>
<td>Change the music player&#39;s volume.</td>
</tr>
<tr>
<td>anal</td>
<td><code>no usage</code></td>
<td>Image of anal sex.</td>
</tr>
<tr>
<td>ass</td>
<td><code>no usage</code></td>
<td>Image of ass.</td>
</tr>
<tr>
<td>boobs</td>
<td><code>no usage</code></td>
<td>Image of boobs.</td>
</tr>
<tr>
<td>erokemo</td>
<td><code>no usage</code></td>
<td>Image of erokemo.</td>
</tr>
<tr>
<td>gonewild</td>
<td><code>no usage</code></td>
<td>Image of gonewild.</td>
</tr>
<tr>
<td>hentai</td>
<td><code>no usage</code></td>
<td>Show&#39;s a random hentai from r/hentai.</td>
</tr>
<tr>
<td>hentaiass</td>
<td><code>no usage</code></td>
<td>Image of hentai ass.</td>
</tr>
<tr>
<td>hentaithigh</td>
<td><code>no usage</code></td>
<td>Hentai thigh.</td>
</tr>
<tr>
<td>hmidriff</td>
<td><code>no usage</code></td>
<td>Image of hentai midriff.</td>
 </tr>
<tr>
<td>ihentai</td>
<td><code>no usage</code></td>
<td>Image of hentai.</td>
</tr>
<tr>
<td>kitsune</td>
<td><code>no usage</code></td>
<td>Image of kitsune.</td>
</tr>
<tr>
<td>lewd</td>
<td><code>no usage</code></td>
<td>A lewd image.</td>
</tr>
<tr>
<td>nekofeet</td>
<td><code>no usage</code></td>
<td>Image of neko feet.</td>
</tr>
<tr>
<td>nekopussy</td>
<td><code>no usage</code></td>
<td>Image of neko pussy.</td>
</tr>
<tr>
<td>nekotits</td>
<td><code>no usage</code></td>
<td>Image of neko tits.</td>
</tr>
<tr>
<td>pgif</td>
<td><code>no usage</code></td>
<td>Gif of porn.</td>
</tr>
<tr>
<td>pornsolo</td>
<td><code>no usage</code></td>
<td>Image of porn solo.</td>
</tr>
<tr>
<td>pussy</td>
<td><code>no usage</code></td>
<td>Image of pussy.</td>
</tr>
<tr>
<td>thigh</td>
<td><code>no usage</code></td>
<td>A image of some thigh porn.</td>
</tr>
<tr>
<td>wallpaper</td>
<td><code>no usage</code></td>
<td>A anime wallpaper (Has a chance to show NSFW).</td>
</tr>
<tr>
<td>about</td>
<td><code>no usage</code></td>
<td>Send detailed info about the client</td>
</tr>
<tr>
<td>blacklist</td>
<td><code>[ add | remove ] [ serverID ]</code></td>
<td>Owners can blacklist a server from using the bot.</td>
</tr>
<tr>
<td>eco</td>
<td><code>[ add | remove ] [ coins ]</code></td>
<td>Add/Remove money to/from user!</td>
</tr>
<tr>
<td>eval</td>
<td><code>[ code ]</code></td>
<td>Evaluate a given code!</td>
</tr>
<tr>
<td>premium-guild</td>
<td><code>[ add | remove ] [ guild id ] [ expire ]</code></td>
<td>Add premium to the guild!</td>
</tr>
<tr>
<td>premium-user</td>
<td><code>[ add | remove ] [ @user ]</code></td>
<td>Owner can remove premium from users!</td>
</tr>
<tr>
<td>set-avatar</td>
<td><code>[ url of image ]</code></td>
<td>Set avatar bot.</td>
</tr>
<tr>
<td>xp-owner</td>
<td><code>Owner CMD</code></td>
<td>Owner CMD</td>
</tr>
<tr>
<td>kiss</td>
<td><code>[@user]</code></td>
<td>Kiss someone.</td>
</tr>
<tr>
<td>rip</td>
<td><code>[@user (or not)]</code></td>
<td>Press f to pay respect.</td>
</tr>
<tr>
<td>slap</td>
<td><code>[@user]</code></td>
<td>Slap someone.</td>
</tr>
<tr>
<td>triggered</td>
<td><code>no usage</code></td>
<td>Make&#39;s a gif of you being triggered.</td>
</tr>
<tr>
<td>wanted</td>
<td><code>[@user (or not)]</code></td>
<td>Wanted dead or alive.</td>
</tr>
<tr>
<td>announce</td>
<td><code>[#channel] [message] [-ping ?]</code></td>
 <td>The bot can send your announcement!</td>
</tr>
<tr>
<td>create-br</td>
<td><code>no usage</code></td>
<td>Creates button role!</td>
</tr>
<tr>
<td>options</td>
<td><code>[ option 1 | ] [ option 2 ] [ option 3 ] [ option 4 ] { To get
a
list to the options do the command without options. }</code>
</td>
<td>Set up some options stuff.</td>
</tr>
<tr>
<td>premium-application</td>
<td><code>[ user | guild] [ reason for wanting premium ]</code></td>
<td>Get premium for you or guild.</td>
</tr>
<tr>
<td>report</td>
<td><code>[bug]</code></td>
<td>Report a bug to the owner of ServerSMP - BOT.</td>
</tr>
<tr>
<td>setup-ticket</td>
<td><code>no usage</code></td>
<td>Setup tickets.</td>
</tr>
<tr>
<td>betrayal</td>
<td><code>no usage</code></td>
<td>Play discord betrayal in vc.</td>
</tr>
<tr>
<td>chess</td>
<td><code>no usage</code></td>
<td>Play discord chess in vc.</td>
</tr>
<tr>
<td>fishing</td>
<td><code>no usage</code></td>
<td>Play discord fishing in vc.</td>
</tr>
<tr>
<td>poker</td>
<td><code>no usage</code></td>
<td>Play discord poker in vc.</td>
</tr>
<tr>
<td>youtube</td>
<td><code>no usage</code></td>
<td>Send&#39;s a link that if you click while in vc will allow you to
watch
youtube videos from discord.</td>
</tr>
<tr>
<td>leaderboard</td>
<td><code>no usage</code></td>
 <td>Show who has the most xp/level on you&#39;re server.</td>
</tr>
<tr>
<td>rank</td>
<td><code>[@user (or not)]</code></td>
<td>Show&#39;s you&#39;re rank card (xp/level).</td>
</tr>
<tr>
<td>rankcard</td>
<td><code>list</code></td>
<td>Options for user rankcards.</td>
</tr>
</tbody>
</table>