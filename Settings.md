### Settings
| Command             | Parameter                 | example            | description  |
| ---                 | :---------------:         |   ---              |     ---      |
| autorole| `-remove, -add` | `f!autorole -add NSFW` | adds a role to the self-assignable list | 
| onjoinrole | `-remove, -current, -add` | `f!onjoinrole -add Members` | automatically gives a role to a new user | 
| setfarewell | `-remove, {user}, {server}` | `f!setgreetings Welcome {user} to {server} ` | sends welcome messages to the channel you used the command in |
| setgreetings | <br> `-channel, -remove, -dm, {user}, {server}` | `f!setgreetings -channel Welcome {user} to {server} ` <br> `f!setgreetings -dm Welcome {user}, please read #rules` | sends welcome messages to the channel you used the command in <br> will send welcome message in users direct messages |
| setprefix | `text` | `f!setprefix` | change the prefix of the bot | 
| updatechan | `-remove, -r, -set, ` | `f!updatechan -set` or `f!updatechan -r` | Felix will sent changelogs to the channel |