## What exactly is this?
This is a bot for Minecraft to automate fishing. Technically it's a headless Minecraft Client, so there is no need for a running Minecraft Instance. It is also able to run it completely without any GUI using the `-nogui` option ([more options](https://github.com/MrKinau/FishingBot/wiki/Command-Line-Options)).

## How do I use the bot?
1. Download the [latest .jar-File](https://github.com/MrKinau/FishingBot/releases) and save it in an empty folder
2. Run the bot with Java. (Either double clicking or RIGHT CLICK → Open with... and select something like Java, JRE, JDK) to start the application
3. In the opened window click on Settings and adjust them to your needs (you can set the server you want the bot to connect there)

<details>
  <summary>Video</summary>

  Click on the Gif to open it on YouTube.
  <a href="https://youtube.com/" target="_blank">![open_fishingbot](https://user-images.githubusercontent.com/13185260/202820491-db22a9f2-1de0-4860-8f36-995cdff8841c.gif)</a>
</details>

## How do I connect to a server?
1. Setup the bot as described in [How do I use the bot?](https://github.com/MrKinau/FishingBot/wiki#how-do-i-use-the-bot) above.
2. Adjust the settings to your needs and make sure to set your server address/port.
3. If the version can not be detected automatically (i.e. BungeeCord or version detection not working) set the "Default MC version" to the version you want the bot to use.
4. Close the settings, click on Start and get guided through the authentication process. Once authenticate the bot will connect to the server and start fishing.

<details>
  <summary>Video</summary>


</details>

## How do I connect to Realms?
1. Setup the bot as described in [How do I use the bot?](https://github.com/MrKinau/FishingBot/wiki#how-do-i-use-the-bot), above
2. Accept the ToS for realms (see https://www.minecraft.net/en-us/realms/terms) in the config. Set realm-accept-tos to true
3. change the realm-id in the config to 0 (using the Gui you can also tick the checkbox)
4. Start the bot. It should print the possible realms to console and open a window with all possible realms. Copy the ID of the desired realm and set it as realm-id in the config or just click on the desired realm.
5. Restart the bot (It might take a bit longer than connecting to a normal server).

## How can I use the bot with a 3rd party launcher (MultiMC/PolyMC)?
1. Download the [latest .jar-File](https://github.com/MrKinau/FishingBot/releases)
2. Create a new instance in MultiMC/PolyMC.
3. Click "Edit Instance" » Select the "Version" tab » "Replace Minecraft.jar" » Select the previously downloaded FishingBot.jar
4. Launch the instance with any account you've configured in your launcher.

## How do I use the bot without GUI? (Windows)
1. SHIFT + RIGHT CLICK at a free space in the folder where you've downloaded the jar
2. Click on "open PowerShell window here"
3. In the upcoming console type `java -jar FishingBot-X.X.X.jar -nogui` (replace X.X.X with the correct version)
4. The bot should start and all it's console output is visible in the PowerShell-Console

## Where can I report a bug or request a feature
You can even report/request it in the [issues section](https://github.com/MrKinau/FishingBot/issues) or join the official [Discord](https://discord.gg/xHpCDYf) and report/request it there.

## Troubleshooting
See [Troubleshooting](https://github.com/MrKinau/FishingBot/wiki/Troubleshooting)

## Config-Options
See [Config](https://github.com/MrKinau/FishingBot/wiki/config)

## Command-Line-Options
See [Command-Line-Options](https://github.com/MrKinau/FishingBot/wiki/Command-Line-Options)

## Bot-Commands
See [Commands](https://github.com/MrKinau/FishingBot/wiki/commands)