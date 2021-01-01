## List of all commands
You can use commands in the console with /\<command\> or as another player on the server writing "\<bot username\>, \<command\>" (replace \<bot username\> with the account username of your bot).

* `/help` displays the help message
* `/bye` let the bot disconnect and shutdown
* `/empty [DIRECTION]` empties the complete inventory of the bot (except its fishing rod)
* `/level` displays the current bots level
* `/stuck` casts the fishing line again (basically performs a right-click)
* `/droprods` drops either your current selected rod, all but your selected rod, or all of your rods (can be changed in Config)
* `/look <YAW> <PITCH> [SPEED]` Changes the direction the bot looks to
* `/summary` dislays a summary of the caught items in the current session and sends it as Discord Embed if Webhook is enabled (NOT AVAILABLE YET)

### Description of placeholders

* `DIRECTION` The Direction the bot should look while executing a command. Possible values: NORTH, EAST, SOUTH, WEST
* `YAW`, `PITCH` The specific direction in Minecraft is calculated of two values: Yaw and pitch. Google it if you don't know what these values are
* `SPEED` Speed is calculated as: How many steps should be done in one tick (50ms)
