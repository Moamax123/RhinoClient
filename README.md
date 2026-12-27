<p align="center"><img src="images/logo.png" alt="RhinoClient logo" width="180"></p>

<h1 align="center">RhinoClient</h1>

<p align="center">A custom launcher and in-game client for Minecraft: Java Edition on Windows.</p>

<p align="center"><a href="../../releases/latest"><b>Download the latest version</b></a></p>

![Home screen of RhinoClient](images/home.png)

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

## In game

The in-game client is a Fabric mod for Minecraft 26.4.1. RhinoClient installs it for you.

![HUD and waypoints in the game](images/hud.png)

- **Rhino menu:** press Right Shift for all HUD, game, visual and performance modules, each with its own settings and hotkey
- **HUD:** move and resize every element, with your own colors
- **Waypoints:** press B to add one and M for the list, saved per world and server
- **Profiles:** save your setup, share it as text or start with a preset
- **Cosmetics:** capes, wings, hats and auras, paid with free daily coins. There is no real-money shop.
- **Restyled menus:** title screen, inventories and options in the Rhino look

| Rhino menu | Title screen |
| --- | --- |
| ![Rhino menu with modules](images/menu.png) | ![Title screen](images/title.png) |
| **Shop in the game** | **Cosmetics** |
| ![Cosmetics shop in the game](images/shop-ingame.png) | ![Player with wings, crown, cape and flame aura](images/cosmetics.png) |

Some servers do not allow waypoints or certain modules. Please check their rules first.

## Installation

1. Download **RhinoClient-Setup.exe** from the [latest release](../../releases/latest) and run it.
2. The installer is not code-signed yet, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**.
3. Choose **FPS Boost einrichten** on the start page, then press **Spielen**.

You need Windows 10 or 11 (64-bit) and a copy of Minecraft: Java Edition. The launcher is currently available in German, the in-game menus in German and English.

## Sign-in and privacy

- Cracked or offline accounts are not supported. Without an account, only Mojang's official demo mode can be started.
- You can play through the official Minecraft Launcher. RhinoClient adds a profile there after asking for permission.
- Direct sign-in uses Microsoft's own sign-in page (OAuth device code flow). It becomes available once Mojang has approved the app. RhinoClient never sees your password.
- Sign-in tokens are stored encrypted on your own PC.
- RhinoClient connects to Microsoft, Mojang, Fabric and Modrinth to sign you in and to load game files and content.

**Shop server:** Coins and cosmetics are stored on the RhinoClient server, which is reached through Cloudflare.

- When you start the game, the mod signs in there. Mojang confirms your account, your password and Minecraft access token are never sent to the server.
- The server stores your Minecraft account ID and name, coins, the days you play in a row, purchases, worn cosmetics, redeemed codes and a log of recent shop activity.
- To show the cosmetics of other players, the mod asks the server about the account IDs of players near you. You can turn this off with the module "Others' cosmetics".

## Contact

Questions or problems? Please open an [issue](../../issues).

## Legal

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

Minecraft is a trademark of Microsoft. All mods belong to their respective authors and are downloaded from Modrinth.
