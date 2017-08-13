# Welcome to the Felix's wiki page for commands!


The default prefix for Felix is **f!** which is why this will be shown in the examples

a few tips about felix 
 * you can write commands in lowercase / uppercase / mixed
 * you can write commands with more than one space between each other,<br/>
   for example will **f!help  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   help** still work



### Generic
| Command             | Parameter                 | example               | description               |
| ---                 | :---------------:         |   ---                 |     ---                   | 
| afk | `-remove`<br/>  | `f!afk -remove` <br/> `f!afk going to sleep` | removes the afk message <br> sets the afk message |
| addtag | `tagname` | `f!addtag Felix` | adds a tag with the content you gave it after you used this command |
| deletetag | `tagname` | `f!deletetag Felix` | deletes a tag |
| edittag | `tagname` | `f!edittag Felix` | you choose the tag you want to edit and then edits the tag afterward |
 feedback | `-bug` <br> `-request` | `f!feedback -bug text` <br>  `f!feedback -request text` | the bug report will be sent to the support server <br> the feature request will be sent to the support server | 
| help |  <br> `command` | `f!help` <br> `f!help help` | shows the categories and their commands <br> shows a detailed help about the command |
| iam | <br> `role` | `f!iam` <br> `f!iam nsfw` | shows a list of available roles <br> the user gets the nsfw role if it's in the list of available roles |
| iamnot | <br> `role` | `f!iamnot` <br> `f!iamnot nsfw` | shows the list of available roles <br> the user removes the nsfw role |
| ping | | `f!ping` | Displays the ping of the bot | 
| sinfo | | `f!sinfo` | Displays info about the server |
| stats | | `f!stats` | Displays some info about Felix |
| uinfo | <br> `@mention` | `f!uinfo` <br> `f!uinfo @Paradox` | Displays info about yourself <br> Displays info about a user |


### Image 
| Command             | Parameter                 | example            | description  |
| ---                 | :---------------:         |   ---              |     ---      |
| awoo | | `f!awoo` | Sends a image link of awoo image |
| cry | | `f!cry` | Sends a image link of anime character crying | 
| cuddle | | `f!cuddle` | Sends a image link of anime character cuddling | 
| hug | | `f!hug` | Sends a image link of anime character hugging | 
| Karen | | `f!karen` | Sends a image link of the anime character Karen Kujou | 
| kiss| | `f!kiss` | Sends a image link of anime character kissing | 
| pat | | `f!pat` | Sends a image link of anime character patting | 
| slap | | `f!slap` | Sends a image link of anime character slapping | 

### Utility
| Command             | Parameter                 | example            | description  |
| ---                 | :---------------:         |   ---              |     ---      |
| anime | `anime` | `f!anime Naruto` | searches for an anime and gives information about the anime| 
| animelist | <br> `mal username` <br> or <br> `@mention and -anime or -manga` | `f!animelist Niputi -anime Naruto` <br> `f!animelist @karen -anime Naruto` | Shows some info the user gave this anime <br><br><br>  Shows some info the user gave this anime if has linked his account with `mallink` |
| announce | `title, color, content, channel name` | `f!announce` | sends a embedded message to a specified channel | 
| cardsearch | `-r, -a, -h, -d, -c, name` | `f!cardsearch guardian` | Shows a list with info of the cards which corresponds to the search | 
| mallink| `-remove, -set, -current` | `f!mallink ` | saves your username in Felix so people don't have to know ur username | 
| maluser| `mal username ` or `@mention` | `f!username Niputi` | shows info about a myanimelist user. Can also be used with @mention if the user had saved their username in Felix with `mallink` | 
| manga | `manga` | `f!manga Gabriel` | Shows a list of mangas which corresponds to the search |
| mdn | `text` | `f!mdn setter` | Show info about a javascript feature | 
| npm | `text` | `f!npm eris` | Show info about a package | 
| steam | | `f!steam Half-Life` | sends a embed showing a bit information about a game |


### Fun 
| Command             | Parameter                 | example            | description  |
| ---                 | :---------------:         |   ---              |     ---      |
| love | `@mention` | `f!love @karen` | Gives a love point to the mentioned user, can be used every 12 hour| 
| urban | `text` | `f!urban anime` | Show urbandictionaries definition on thing you have chosen | 

### Moderation
| Command             | Parameter                 | example            | description  |
| ---                 | :---------------:         |   ---              |     ---      |
| getlevel | <br> `-c, -r, -all` | `f!getlevel` <br> `f!getlevel -c general` | will return the level of the server <br> Will return the level of the channel `#general` <br> Will return the level of the role `Moderator` <br> Will return the list of everything that has a level on the server |
| removelevel | <br><br> `-r, -u, -c` | `f!removelevel` <br> `f!removelevel -r Moderators` <br> `f!removelevel -u @mention` <br> `f!removelevel -c general` | Will remove the server level <br> Will remove the level of the role `Moderators`<br><br> Will remove the level from the user <br><br> Will remove the level of the channel `#general`
| resetall | | `f!resetall` |resets all settings to default (prefix, levels, onjoinrole, welcome....) everything. |
| resetlevels | | `f!resetlevels` | Reset every levels on the server |



### Settings
| Command             | Parameter                 | example            | description  |
| ---                 | :---------------:         |   ---              |     ---      |
| autorole| `-remove, -add` | `f!autorole -add NSFW` | adds a role to the self-assignable list | 
| onjoinrole | `-remove, -current, -add` | `f!onjoinrole -add Members` | automatically gives a role to a new user | 
| setfarewell | `-remove, {user}, {server}` | `f!setgreetings Welcome {user} to {server} ` | sends welcome messages to the channel you used the command in |
| setgreetings | <br> `-channel, -remove, -dm, {user}, {server}` | `f!setgreetings -channel Welcome {user} to {server} ` <br> `f!setgreetings -dm Welcome {user}, please read #rules` | sends welcome messages to the channel you used the command in <br> will send welcome message in users direct messages |
| setprefix | `text` | `f!setprefix` | change the prefix of the bot | 
| updatechan | `-remove, -r, -set, ` | `f!updatechan -set` or `f!updatechan -r` | Felix will sent changelogs to the channel |