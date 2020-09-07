## What exactly is this?
This is a bot for Minecraft to automate fishing. Technically it's a headless Minecraft Client, so there is no need for a running Minecraft Instance. It is also able to run it completely without any GUI using the `-nogui` option (more options [here](https://github.com/MrKinau/FishingBot/wiki/Command-Line-Options)).

## How do I use the bot?
1. Download the latest .jar-File ([here](https://github.com/MrKinau/FishingBot/releases)) and save it in an empty folder
2. Run the bot with Java. (Either double clicking or RIGHT CLICK -> Open with... and select something like Java, JRE, JDK)
3. Click Edit -> Open config... to open the config and modify it as you want (change at least account-username and account-password to you credentials)
4. Restart

## How do I use the bot without GUI? (Windows)
1. SHIFT + RIGHT CLICK at a free space in the folder where you've downloaded the jar
2. Click on "open PowerShell window here"
3. In the upcoming console type java -jar FishingBot-X.X.X.jar (replace X.X.X with the correct version)
4. The bot should start and all it's console output is visible in the PowerShell-Console

## How do I connect to Realms?
1. Setup the bot as described in _How do I use the bot?_ ([here](https://github.com/MrKinau/FishingBot/wiki#how-do-i-use-the-bot))
2. Accept the ToS for realms (see https://www.minecraft.net/en-us/realms/terms) in the config. Set realm-accept-tos to true
3. change the realm-id in the config to 0
4. Start the bot. It should print the possible realms to console and open a window with all possible realms. Copy the ID of the desired realm and set it as realm-id in the config.
5. restart the bot (It might take a bit longer than connecting to a normal server).

## Where can I report a bug or request a feature
You can even report it in the issues section [here](https://github.com/MrKinau/FishingBot/issues) or join the official [Discord](https://discord.gg/hyqQBW).

## Troubleshooting
See [Troubleshooting](https://github.com/MrKinau/FishingBot/wiki/Troubleshooting)

## Config-Options
See [Config](https://github.com/MrKinau/FishingBot/wiki/config)

## Command-Line-Options
See [Command-Line-Options](https://github.com/MrKinau/FishingBot/wiki/Command-Line-Options)

## Bot-Commands
See [Commands](https://github.com/MrKinau/FishingBot/wiki/commands)