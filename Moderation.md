### Moderation
| Command             | Parameter                 | example            | description  |
| ---                 | ---------------         |   ---              |     ---      |
| announce | | `f!announce` | sends a embedded message to a specified channel after some questions |
| clear | <br> `number, -b, -u ur, -bu ur` | `f!clear 40` <br> `f!clear 45 -b` <br> `f!clear 30 -u resolvable` <br> `f!clear 25 -bu resolvable` | removes 40 messages <br> removes 45 messages from bots <br> removes 30 messages from a user <br> removes 25 messages from a bot |
|`setpermission`<br>`setperm`<br>`sp`|<br>`-c (channel(s))`<br>`-r (role(s))`<br>`-u (user(s))`| `f!sp ping`<br>`f!sp ping -r Moderators`<br>`f!sp ping -u resolvable(s)`<br>`f!sp ping -c general` | Adds the permission to the server permission<br>Adds the permission of the role `Moderators`<br>Adds the permission to the user<br>Adds the permission of the channel `#general`|
| settings| | `f!settings` | you choose to reset prefix, permissions or everything | 
| `removepermission`<br>`removeperm`<br>`rp` | <br>`-c (channel(s))`<br>`-r (role(s))`<br>`-u (user(s))`| `f!rp ping` <br> `f!rp ping -r Moderators` <br> `f!rp ping -u resolvable(s)` <br> `f!rp ping -c general` | Remove the permission from the server level <br> Remove the permission of the role `Moderators`<br> Remove the permission from the user <br> Removes the permission of the channel `#general`|
| `getpermissions`<br>`getperms`<br>`gp` | <br>`-c (channel)`<br>`-r (role(s))`<br>`-u (user(s))` | `f!gp` <br> `f!gp -c general`<br> `f!gp -r moderator`<br> `f!gp -u resolvable(s)` | A box shows permissions set for the server <br> A box shows permissions set for the channel `#general` <br> A box shows permissions set for the role `Moderator` <br> A box shows permission set for the user(s) |

### Additional information about the permission system
1. Permission priority
     - Administrator permission > user > role > Channel > Server
     - Administrator permission > false / nothing > true
     - Commands > categories

2. Ways to set a permission
     - `f!sp generic* false` disables all the commands in a category 
     - `f!sp ping false` disable that specific command
