# Moderation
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

## Felix's automatic invite filtering system

Sometimes bad things happen, a random user spawn out of nowhere and starts spamming invites to their server and that's like bad ;-;
Especially when there's no moderator looking at this moment, that's why Felix's automatic invite filtering system has been developed

### Behavior

The system is disabled by default, once enabled Felix will start deleting automatically every message containing invites.

You can enable automatic warns for advertisements, so every-time a user try to advertize their servers they will be automatically warned and thus
triggers the action set to be taken at specific warns count if they continue.

Regardless of if the warnings are enabled, the message will only be deleted and the user won't be warned if the invite can't be resolved to an actual server

Also, messages from administrator will be ignored by the automatic filtering system and therefore will never be deleted.

### White-listing servers

Just to avoid any misunderstanding, Felix sometimes refer to servers as "guilds", this is the name of the servers rather than "servers" in Discord's API so this is why ^

You can whitelist servers in the `modconfig` command, messages containing invites to white-listed servers won't be deleted.

White-listing is by ID, to get a server ID you need to have the `Developer mode` enabled (User settings => Appearance => Developer mode) then right click on the server
and click on `Copy ID`

### Tags

You can set a custom message to be sent when a user is warned for advertising, here are the tags you can currently use:

`%WARNCOUNT%` The total count of warns the user has

`%GUILD%` The name of the server the user has just been warned in

## Felix's mute system

This section explains the whole system behind Felix's mutes

### Default behavior

By default, you need to create a role named `muted`, once created Felix will automatically log a mute in the mod-log if its added manually to a user and will 
give it to the specified user in the mute command.

The mute command takes care of the permissions for you, and will, every-time you mute someone, check all channels and deny the permissions 
of sending messages and reacting in each if it wasn't already the case.

### Custom muted roles/behavior

You might not want your role to be named `muted`, or want to set specific permissions yourself (like mute for only one channel) and maybe you even want
to have multiple muted roles. For all those cases, you can use custom muted roles which you can set with the `modconfig` command.

When adding a custom muted role, you will be prompted to input a name, this is optional and the default name will be the role name. The name will be used
in moderation cases and such like the following:

![Custom mute cases](https://cdn.discordapp.com/attachments/288695210723246080/408248059693105163/unknown.png)

Custom muted roles overrides Felix's default behavior, therefore Felix will not edit any permission and only give the role when the mute command is used.
You can also add the `muted` role as a custom one, it will override the default behavior as well.

If there is multiple different custom muted roles, each time a moderator uses the `mute` command, they will be prompted to select the role to add to the user.

Felix will also listen to roles changes on the server, meaning that if you manually add any muted role to a member, it will automatically be logged in the mod-log
(If enabled, of course)

