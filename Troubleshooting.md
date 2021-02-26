## It always says Invalid credentials. Invalid username or password.
This can have several reasons. 
1. Watch out your logs folder and lookup the login name of the last log log0.log. You can find the login name in this line `Try to authenticate FishingBot:********  (in this time FishingBot is the login name)` If the login name is not your specified e-mail-address or login you should check if you changed it in the config.
2. If you logged in too often Mojang tends to ban your IP-Address. This means you can not log in to any Minecraft account for a while. Just wait or change your IP.
3. You have to choose the correct authentication service. New Minecraft accounts use Microsoft accounts to authenticate. If your account is pretty new or you transferred it to Microsoft, you have to use the MICROSOFT authentication service.

## Login failed: {"translate":"multiplayer.disconnect.outdated_client","with":["1.16.2"]
The auto-version-detection might not work for every Minecraft version. You may have to set the default-protocol in the config to the version the server runs on.

## Still having issues?
If you still have issues with using the bot, you are free to create an [issue](https://github.com/MrKinau/FishingBot/issues) or join my [Discord](https://discord.gg/xHpCDYf)