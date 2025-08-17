## What exactly is this?
This is a bot for Minecraft to automate fishing. Technically it's a headless Minecraft Client, so there is no need for a running Minecraft Instance. It is also able to run it completely without any GUI using the `-nogui` option ([more options](https://github.com/MrKinau/FishingBot/wiki/Command-Line-Options)).

## How do I use the bot?
> [!IMPORTANT]  
> Oracle ended shipping JavaFX from it's legacy Java 8 builds since March 2025.
> As this application is built upon JavaFX the GUI won't work if you still use Java 8.
> Your options are:
> 1. Use a somewhat recent Java version (everything above Java 11 should work) (e.g. [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) or [Eclipse Temurin JRE or JDK](https://adoptium.net/temurin/releases/) or [Azul Zulu JRE or JDK](https://www.azul.com/downloads/?package=jre#zulu))
> 2. If you are dependend to legacy Java 8, you can use [Azul Zulu Java 8 JRE FX](https://www.azul.com/downloads/?version=java-8-lts&package=jre-fx#zulu) which still contains a maintained version of JavaFX within legacy Java 8.

1. Download the [latest .jar-File](https://github.com/MrKinau/FishingBot/releases) and save it in an empty folder.
2. Run the bot with Java. (Either double clicking or RIGHT CLICK → Open with... and select something like Java, JRE, JDK) to start the application.
3. In the opened window click on Settings and adjust them to your needs (you can set the server you want the bot to connect there).

<details>
  <summary>Video</summary>

  <a href="https://youtu.be/Yz4oRZYjm3E" target="_blank">![open_fishingbot](https://user-images.githubusercontent.com/13185260/202826067-12738fd5-3fdf-4a8c-8133-d72db25b4cae.gif)</a>

  Click on the Gif to open it on YouTube.
</details>

## How do I connect to a server?
1. Setup the bot as described in [How do I use the bot?](https://github.com/MrKinau/FishingBot/wiki#how-do-i-use-the-bot) above.
2. Adjust the settings to your needs and make sure to set your server address/port.
3. If the version can not be detected automatically (i.e. BungeeCord or version detection not working) set the "Default MC version" to the version you want the bot to use.
4. Close the settings, click on Start and get guided through the authentication process. Once authenticate the bot will connect to the server and start fishing.

<details>
  <summary>Video</summary>

  <a href="https://youtu.be/d0hOMLg5auc" target="_blank">![run_fishingbot](https://user-images.githubusercontent.com/13185260/202826085-f28c5f53-0b97-4649-aa12-caab12e2785f.gif)</a>

  Click on the Gif to open it on YouTube.
</details>

## How do I connect to Realms?
1. Setup the bot as described in [How do I use the bot?](https://github.com/MrKinau/FishingBot/wiki#how-do-i-use-the-bot) above.
2. In the settings tick the checkbox "Use realms (Select realm at first start)" and accept the Realms [ToS](https://www.minecraft.net/en-us/realms/terms) by ticking the checkbox "Accept the Realms ToS".
3. Start the bot. It should display the possible realms in a dialog. Select your desired realm and click "ok". If the realm you want the bot to connect to is not listed make sure the invitation is accepted by the used account.

## How do I use the bot in Singleplayer?

If you want to use the bot in Singleplayer it needs to connect to your SP-World as "cracked"-Account using the "Open to LAN"-Feature. Instruction:
1. Setup the bot as described in [How do I use the bot?](https://github.com/MrKinau/FishingBot/wiki#how-do-i-use-the-bot) above.
2. Go to `Settings` and set `Account` » `Username (only offline mode)` to some random name like `FishingBot`
3. Go to `Settings` and set `Server` » `Online mode` to `false` (uncheck it)
4. Keep the `Server IP` at `127.0.0.1`
5. Start Minecraft and click on `Open to Lan` and remember the port (which should be displayed in the chat)
6. Go to `Settings` and set `Server` » `Port` to the number which was displayed in the chat
7. Close the settings (they save automatically)
8. Click on `Start`

## How can I use the bot with a 3rd party launcher (MultiMC/PolyMC/Prism Launcher)?
1. Download the [latest .jar-File](https://github.com/MrKinau/FishingBot/releases).
2. Create a new instance in MultiMC/PolyMC/Prism Launcher.
3. Click "Edit Instance" » Select the "Version" tab » "Replace Minecraft.jar" » Select the previously downloaded FishingBot.jar
4. Launch the instance with any account you've configured in your launcher.

<details>
  <summary>Video</summary>

  <a href="https://youtu.be/-bQ2TwH_XfM" target="_blank">![onesix](https://user-images.githubusercontent.com/13185260/202827205-fa1f6254-9b66-4700-89dd-c43883df5f2f.gif)</a>

  Click on the Gif to open it on YouTube.
</details>

## How do I use the bot without GUI? (Windows)
1. SHIFT + RIGHT CLICK at a free space in the folder where you've downloaded the jar
2. Click on "open PowerShell window here"
3. In the upcoming console type `java -jar FishingBot-X.X.X.jar -nogui` (replace X.X.X with the correct version)
4. The bot should start and all it's console output is visible in the PowerShell-Console

## Where can I report a bug or request a feature
You can report bugs or request new features it in the [issues section](https://github.com/MrKinau/FishingBot/issues) or join the official [Discord](https://discord.gg/xHpCDYf) and get support there.

## Troubleshooting
See [Troubleshooting](https://github.com/MrKinau/FishingBot/wiki/Troubleshooting)

## Config-Options
See [Config](https://github.com/MrKinau/FishingBot/wiki/config)

## Command-Line-Options
See [Command-Line-Options](https://github.com/MrKinau/FishingBot/wiki/Command-Line-Options)

## Bot-Commands
See [Commands](https://github.com/MrKinau/FishingBot/wiki/commands)

## Use the bots docker image
See [Use with docker](https://github.com/MrKinau/FishingBot/wiki/Use-with-docker)