# _Korosensei_
***
The bot was created for discord, if you wish to use(host) the bot then please modify the information contained in the config dictionary
The bot has an ai command for collecting training data in sqlite3 from the discord platform.<br>
But this is very basic and we will be switching to deep learning.
***
## commands

**$chat** : chats with the ai (only in revision-a)<br>
aliases: $c, $ch, $cha<br>
<br>
**$load**: loads a cog.<br>
**$unload**: uloads a cog<br>
**$reload**: reloads a cog<br>
<br>
**$8ball**: good old 8ball<br>
*aliases*: $8b<br>
**$ping**: returns the latency<br>
**$graffiti**: sends a big ASCII heart for now.<br>
*Aliases*:$art

**$unban**: unbans a member<br>
*usage*: unbanning a member <br >for eg: ubanning a member 'example#2341'<br>
`$unban example#2341`<br>
<br>
**$ban**: bans a member<br>
*usage*: `$ban @example#2341 <reason>`<br>
<br>
**$kick**: kicks a member<br>
*usage*: `$kick @example#2341 <reason>`<br>
<br>
**$clear**: deletes amount of specified messages in a channel, default value is 5.<br>
*usage*: for clearing 5 messages `$clear`<br>
    for clearing 'x' amount of messages `$clear x` where x is a positive integer!<br>
**$sudo**(only revision-a):A command group which can only be used by the bot owner, any commands that are useful for bot's maintenance are grouped over here, or commands that could be maliciously used.
<br>
**$level(only revision-a)**:returns a user's level or the person who used the command.<br>
*usage*:for your own level `$level`<br>
    For another user's level `$level example#1234` or `$level @example`[user mention]
<br>
**$leaderboard(only revision-a)**: give the ranking of the top 10 users with the highest XP.
*aliases*:$lb