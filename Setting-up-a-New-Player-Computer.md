This guide is tested on a Mac Mini with OS X El Capitan (10.11.3) but may work on other versions of OS X.

## Hardware

- Pair Bluetooth keyboard and mouse
- Connect DMX Interface 
- Connect projector HDMI cable
- Connect audio system

## Software

### Install Storypalette Player 

- Download the latest version from [here](https://github.com/storypalette/storypalette-player-app/releases)
- Unzip and copy `Storypalette Player.app` to `\Applications`
- Use a text editor, such as [Atom](https://atom.io) to create a new text file `config.js` with the following content:  

```js
module.exports = {
  // Player user's username and password
  credentials: {
    username: '<player username goes here>',
    password: '<player password goes here>'
  },

  // URL to the Player interface
  playerUrl: 'http://player.storypalette.net',

  // If true: start in fullscreen and hide mouse cursor
  kioskMode: true,

  // Wait this many ms before creating windows.
  // Useful in a kiosk environment with other applications running.
  windowDelay: 5000,
};
```
- Move `config.js` to `~/Library/Application Support/Storypalette Player/config.js`
  - Tip: `~` is your user folder so the path for me is `/Users/erik/Library/Application Support/Storypalette Player/`
  - Tip: Follow [these instructions](http://osxdaily.com/2013/10/28/show-user-library-folder-os-x-mavericks/) if you can't see your `Library` folder

- Download Install storypalette-player-app
  - Follow instructions here: https://github.com/storypalette/storypalette-player-app

- Setup TeamViewer: Remote support and maintenance
Download and install application
http://download.teamviewer.com/download/TeamViewer.dmg
During installation set personal password for unintended access to s*********e
Assign computer to Unsworn account
Make sure unattended access works
Add computer to web interface https://login.teamviewer.com

## Computer Settings
- System Preferences → Sharing
  - Enter computer name, for example “sp-msb-grottan"
- System Preferences → Dock
  - Check Automatically hide and show the Dock
- System Preferences → Notifications
  - Turn on Do Not Disturb 03:00 - 02:59
- System Preferences → AppStore
  - Disable Automatically check for updates
- System Preferences → Users and Groups
  - Login Options → Automatic Login On
- System Preferences → Security and Privacy
  - General → Disable Require password
- System Preferences → Desktop and Screen Saver
  - Start after → Never
- System Preferences → Energy Saver
  - Turn off display → Never
  - Disable Put hard disk to sleep
  - Enable Startup automatically after a power failure
  - Disable Power Nap
  - Schedule
    - Start/wake up Every day, 7.00
    - Turn Off Every day, 23.00
- System Preferences → Sound
  - Minimize Alert Volume
  - Uncheck Play user interface sound
- System Preferences → Bluetooth → Advanced
- Uncheck all “Open Bluethooth Setup Assistant…” boxes
