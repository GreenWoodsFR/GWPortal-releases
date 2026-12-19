# GreenWoods Launcher (GWPortal)

The desktop launcher of **GreenWoods**, a private French Discord community that runs a whitelisted, modded Minecraft: Java Edition server (NeoForge 1.21.1).

This repository holds the signed Windows installers and the auto-update feed. The source code is private.

![The launcher's home screen](docs/launcher.webp)

## What it does

- Installs everything the game needs: the Java runtime from Mojang, NeoForge, the community modpack and its configuration. Every file is checked against its published hash.
- **Dev mode**, for the community's mod developers: picks a branch of our mod, downloads its latest build and installs it in a separate instance.
- Joins the GreenWoods server in one click.
- Updates itself: a small start window installs a new version before the launcher opens.

![The start window installing an update](docs/start-window.png)

## Accounts

- **Discord**: GreenWoods members sign in with Discord. Their roles on the community server decide what they can open (the modpack, the test builds, the dev builds).
- **Microsoft** (in progress): players sign in with their own Microsoft account to play.
  - The launcher uses the device code flow with a public client: it never sees a password and holds no client secret.
  - It calls the Minecraft services to get the access token, check that the account owns Minecraft: Java Edition, and read the profile (name, UUID, skin).
  - Tokens are stored in the operating system's keychain and sent only to Microsoft, Xbox Live and Minecraft services.
- **No offline mode.** Only accounts that own Minecraft: Java Edition can play, and the server runs in online mode.

## Install

Download `GWPortal_<version>_x64-setup.exe` from the [latest release](https://github.com/GreenWoodsFR/GWPortal-releases/releases/latest) and run it. It installs for the current user only, with no administrator rights.

The installer has no Authenticode signature yet, so Windows SmartScreen warns on first install ("More info", then "Run anyway"). Updates are signed with the launcher's update key and checked before they are installed.

## Releases

- Each release holds the installer, its update signature (`.sig`) and `latest.json`, the feed the launcher reads at startup.
- Version numbers follow `0.x.y` while the launcher is in development.

---

**En français.** Launcher de la communauté GreenWoods : il installe Java, NeoForge et le modpack, et rejoint le serveur en un clic. Il se met à jour tout seul au démarrage. Connexion par Discord, puis par ton compte Microsoft pour jouer : pas de mode hors ligne, il faut posséder Minecraft: Java Edition. Télécharge l'installeur dans la [dernière version](https://github.com/GreenWoodsFR/GWPortal-releases/releases/latest).

Minecraft is a trademark of Mojang AB. GreenWoods is not affiliated with Mojang or Microsoft.
