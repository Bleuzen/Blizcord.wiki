This project (and the wiki) is still in a very early stage.

### How to install
1. Download deb, pkg.tar.xz or zip from the [Releases](https://github.com/Bleuzen/Blizcord/releases) page.
2. Install
 - on Debian based Linux: install the deb package:
   `sudo dpkg -i blizcord-0.3.0.1.deb`
 - on Arch Linux:
   `sudo pacman -U blizcord-0.3.0.1-1-any.pkg.tar.xz `
 - on everything else: extract the Zip file

3. Run

  **Linux**:
   - If installed using the Debian (deb) or arch (pkg.tar.xz) package:
       Open a Terminal and type `blizcord` or `blizcord-gui`
   - Zip Version: `chmod +x Blizcord.sh` and `./Blizcord`

  **Windows**:
 - Double click the exe file for the GUI
 - Or start the bat file


### Setup with GUI
Open the GUI and click on the `Edit` button.

To get your Bot token, follow this link: https://discordapp.com/developers/applications/me

Click on `New App` -> Give it a name, description and icon and click `Create App` -> `Create a Bot User` -> `Yes, do it!` -> Under APP BOT USER behind 'Token:' click on `click to reveal` -> copy the shown token and paste it into the Blizcord GUI behind 'Bot token:'.

The other options you can setup as you want.


**Config Options**

Control channel: A name of a text channel, where you can control the bot. It will read all messages / commands from this channel. Type `!help` into this channel to see all commands.

Command prefix: self explaining

Voice channel: The voice channel which the bot joins when it starts playing music / sounds.

Admins role: A name of a role on your server. All user that are in this role, can control the bot.

Display song as game: If the bot should display the current song's title as it's game.

Update check: How often it should check for updates.


**When you are done, hit `Apply` and (in the main window) `Start`.**