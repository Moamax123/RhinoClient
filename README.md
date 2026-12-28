<p align="center"><img src="images/logo.png" alt="RhinoClient logo" width="180"></p>

<h1 align="center">RhinoClient</h1>

<p align="center">A launcher and in-game client for Minecraft: Java Edition on Windows, macOS and Linux.<br>Now with Bedrock Edition on Windows.</p>

<p align="center"><a href="../../releases/latest"><b>Download the latest version</b></a></p>

<p align="center"><a href="#launcher">Launcher</a> · <a href="#java-edition">Java Edition</a> · <a href="#bedrock-edition">Bedrock Edition</a> · <a href="#installation">Installation</a> · <a href="#sign-in-and-privacy">Privacy</a></p>

![Home screen of RhinoClient](images/home.png)

| | Java Edition | Bedrock Edition |
| --- | --- | --- |
| **Systems** | Windows, macOS, Linux | Windows |
| **Rhino menus** | Yes | Start screen, pause menu and inventory |
| **Right Shift menu and HUD** | Yes | Yes, as an overlay |
| **Find add-ons** | Modrinth | CurseForge |
| **FPS Boost, waypoints, cosmetics** | Yes | No |

## Launcher

- **Instances:** separate worlds, mods and settings for every setup, with backups, export and playtime
- **Rhino FPS Boost:** one click sets up Fabric with Sodium, Lithium, FerriteCore, EntityCulling and ImmediatelyFast
- **Modrinth browser:** find and install mods, shaders, resource packs and Fabric modpacks
- **Performance settings:** memory and Java options, globally or per instance
- **Live console:** colored game output with hints after a crash
- **Themes:** your own colors, fonts, layout and background picture or video

| Manage an instance | Discover mods |
| --- | --- |
| ![Instance with installed mods](images/instance.png) | ![Modrinth browser](images/discover.png) |
| **Cosmetics shop** | **Design your launcher** |
| ![Cosmetics shop in the launcher](images/shop.png) | ![Theme settings](images/design.png) |

## Java Edition

The in-game client is a Fabric mod for Minecraft: Java Edition 26.4.1. RhinoClient installs it for you.

![HUD and waypoints in the game](images/hud.png)

- **Rhino menu:** press Right Shift for all HUD, game, visual and performance modules, each with its own settings and hotkey
- **HUD:** move and resize every element, with your own colors
- **Waypoints:** press B to add one and M for the list, saved per world and server
- **Profiles:** save your setup, share it as text or start with a preset
- **Cosmetics:** capes, wings, hats, auras and trails, paid with free daily coins. The shop also works when the RhinoClient server is offline. There is no real-money shop.
- **Friends and chat:** add friends by name, see who is playing and write to them
- **Play together:** invite friends into your singleplayer world, no router setup needed
- **RhinoClient badge:** the logo in the tab list and next to names shows who else uses RhinoClient, and you see their cosmetics
- **Rhino+:** ask the owner for it in the game, it is free. It adds a badge with a plus, animated name colors, 10 extra cosmetics, particle effects and double daily coins
- **Switch account:** change between your Microsoft accounts from the title screen, Minecraft restarts for it
- **Restyled menus:** title screen, inventories and options in the Rhino look

| Rhino menu | Title screen |
| --- | --- |
| ![Rhino menu with modules](images/menu.png) | ![Title screen](images/title.png) |
| **Shop in the game** | **Cosmetics** |
| ![Cosmetics shop in the game](images/shop-ingame.png) | ![Player with wings, crown, cape and flame aura](images/cosmetics.png) |

Some servers do not allow waypoints or certain modules. Please check their rules first.

## Bedrock Edition

RhinoClient also starts Minecraft for Windows and manages its packs and worlds.

- **Rhino menus:** start screen, pause menu, inventory and buttons in the Rhino look
- **Right Shift menu and HUD:** keystrokes, CPS, clock, playtime, stopwatch, CPU and RAM, a note and your own crosshair. Move everything where you want it
- **Packs and worlds:** import `.mcpack`, `.mcaddon` and `.mcworld` files by drag and drop and choose the packs for each world
- **Add-ons:** search CurseForge and import your downloads with one click

| Bedrock page in the launcher | Start screen |
| --- | --- |
| ![Bedrock page with worlds](images/bedrock.png) | ![Bedrock start screen in the Rhino look](images/bedrock-start.png) |
| **Right Shift menu** | **Pause menu and HUD** |
| ![Right Shift menu with HUD modules](images/bedrock-menu.png) | ![Bedrock pause menu with the HUD](images/bedrock-pause.png) |

Turn on **Rhino-Menüs** and **Rechts-Shift-Menü und HUD** on the Bedrock page before you start the game. Both are off by default.

- The HUD needs the launcher to stay open. Minimized is fine.
- The Play and Settings screens keep their normal look, because packs cannot change them.
- FPS, ping and coordinates are not available in the Bedrock HUD.

## Installation

Download the file for your system from the [latest release](../../releases/latest):

| System | File |
| --- | --- |
| Windows 10 or 11 (64-bit) | `RhinoClient-Setup.exe` |
| Mac with Apple chip | `RhinoClient-Mac-arm64.dmg` |
| Mac with Intel processor (experimental) | `RhinoClient-Mac-x64.dmg` |
| Ubuntu, Debian, Linux Mint (64-bit Intel or AMD) | `RhinoClient-Linux.deb` |
| Other Linux systems (64-bit Intel or AMD) | `RhinoClient-Linux.AppImage` |

RhinoClient is not signed with a paid certificate yet, so your system may warn you the first time:

- **Windows:** click **More info**, then **Run anyway**.
- **macOS:** drag RhinoClient into Applications and open it once. Then go to **System Settings > Privacy & Security** and click **Open Anyway**.
- **Linux AppImage:** allow the file to run as a program in its properties. Some systems also need FUSE 2.

**Java:** choose **FPS Boost einrichten** on the start page and press **Spielen**.

**Bedrock:** open the **Bedrock** page and press **Spielen**.

You need your own copy of Minecraft: Java Edition, or Minecraft for Windows if you want to play Bedrock. The launcher is currently available in German, the in-game menus in German and English.

## Sign-in and privacy

- Cracked or offline accounts are not supported. Without an account, only Mojang's official demo mode can be started.
- You can play through the official Minecraft Launcher. RhinoClient adds a profile there after asking for permission. On Linux, the Flatpak version of that launcher is not supported.
- Direct sign-in uses Microsoft's own sign-in page (OAuth device code flow). It becomes available once Mojang has approved the app. RhinoClient never sees your password.
- Sign-in tokens are stored encrypted on your own computer.
- RhinoClient connects to Microsoft, Mojang, Fabric and Modrinth to sign you in and to load game files and content.
- The Bedrock add-on search goes through the RhinoClient server or opens the CurseForge website.
- The Bedrock HUD only reads the keys it needs while Bedrock is in front. Key presses are not saved or sent anywhere.

**Shop server:** Coins and cosmetics are stored on your computer. When the RhinoClient server is online, the launcher syncs them with it through Cloudflare. Codes work without it.

- When you start the game, RhinoClient signs you in there. Mojang confirms your account, your password and Minecraft access token are never sent to the server.
- The server stores your Minecraft account ID and name, coins, the days you play in a row, purchases, worn cosmetics, redeemed codes and a log of recent shop activity.
- To show the cosmetics of other players, RhinoClient asks the server about the account IDs of players near you. You can turn this off with the module "Others' cosmetics".

**Friends, chat, codes, shared worlds and badge:** these use a small RhinoClient service at Cloudflare. It proves your account with a key signed by Mojang and never sees your password or access token.

- It stores your Minecraft account ID, friends, requests, worn cosmetics, when you last played and the last 200 messages per friend for up to 30 days.
- The chat is not end-to-end encrypted, so the operator of the service could read it. Removing a friend deletes the chat.
- It also remembers which codes you redeemed, who has Rhino+ and their name style, open Rhino+ requests with their message, and the account IDs of players who get a personal discount.
- When you invite a friend into your world, your two computers connect directly and learn each other's IP address. If that fails, the connection goes through the service. Only friends you invite can join this way. Minecraft also opens the world to players in your local network.
- Other RhinoClient players can see whether you are playing and whether you have Rhino+. Turn off the module "Friends and chat" to disconnect.

## Contact

Questions or problems? Please open an [issue](../../issues).

## Legal

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

Minecraft is a trademark of Microsoft. All mods belong to their respective authors and are downloaded from Modrinth. Bedrock add-ons come from CurseForge and belong to their authors.
