# kombify for Home Assistant

This integration makes the kombify Companion the assistant of your Home Assistant.

- **Talk to it.** On Home Assistant Voice Preview Edition, ESPHome satellites and everything else that uses Assist, also by
  typing. It hears and speaks Arabic, Chinese, English, French, German, Hindi and Spanish.
- **Let it see and switch your home.** Lights, switches, scenes, thermostats, blinds and players.
- **Let it show and play.** A picture, a film or sound from the web on the TVs and speakers of your Home Assistant.

The [guide](https://docs.kombify.io/apps/companion/home-assistant) has all of this in Arabic, Chinese, English, French, German, Hindi and Spanish.

kombify is in beta: features can still change.

## What you need

- Home Assistant 2026.9 to 2026.12.
- A [kombify](https://kombify.io) account. The Companion sees and switches your home if your plan includes connecting a home.
  Without it, it still answers.
- A GitHub account. Home Assistant reads this repository from GitHub and asks you once to connect your account.

A home that kombify StackKits set up has this integration already. Do not install it a second time.

## Install

[![Open this repository in your Home Assistant.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=kombifyio&repository=kombify-home-assistant&category=integration)

**Home Assistant 2026.11 and 2026.12** have a Marketplace built in. The button opens this repository there.

1. If Home Assistant asks for it, connect GitHub: it shows a code, and you enter that code at GitHub.
2. Select **Install**.

Without the button: **Settings > Marketplace > Add from link**, then `kombifyio/kombify-home-assistant`.

**Home Assistant 2026.9 and 2026.10** use [HACS](https://hacs.xyz/docs/use/) for this. Set it up first if you do not have it.

1. Use the button and add the repository.
2. Select **Download**, then restart Home Assistant.

## Connect

[![Connect kombify in your Home Assistant.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=kombify)

1. The Marketplace opens the setup by itself after the installation. Otherwise use the button, or
   **Settings > Devices & services > Add integration > kombify**.
2. Home Assistant shows a link, a code and a QR code. Open the link on any device or scan the QR code, sign in to kombify and
   check that it shows the same code.
3. Answer one question: where should the Companion answer?
   - **On all voice devices** makes it the assistant for this home.
   - **Only where I choose it** keeps your current assistant. You choose kombify for single devices.

You can change this at any time under **Settings > Voice assistants**. You never type a password or a token into Home Assistant.

## What it can switch

| Kind | What the Companion can do |
| --- | --- |
| Lights | on, off, brightness |
| Switches | toggle |
| Scenes | activate, if the scene consists of lights, switches and thermostats |
| Thermostats | set a temperature from 5 to 35 °C |
| Blinds, curtains, shades, shutters, awnings | open, close, stop |
| Players | on, off, play, pause, stop, skip, jump to a time, shuffle, repeat, volume, mute, input |
| Remote controls | the keys of a TV, see [below](#remote-control) |

**Locks, alarm systems, sirens, garage doors, gates, and doors and windows with a motor are never switched.** The Companion only
sees their state.

**Names count too.** A relay that opens a door is a plain switch to Home Assistant. So the Companion only sees the state of a switch,
light, blind or scene whose name, entity ID or device name says that it is a door, an entrance, a gate, a garage, a lock, a bolt, an
alarm, a siren or a safe, in Arabic, Chinese, English, French, German, Hindi or Spanish. A scene or group with such a device in it is
not switched either.

- If a switch opens a door in your home, its name has to say so. kombify cannot know what "Relay 3" does.
- A lamp called "Front door light" is not switched either; a lamp called after the entrance is. If you want it switched, take the word
  out of its name, its entity ID and the name of its device.
- The words garage, alarm, lock, gate and siren also stop a thermostat, and they count inside other words such as "clock".

The Companion sees up to 400 entities of a home. A device, camera or room is tied to the Home Assistant that reported it.
If you replace Home Assistant, refresh the device list and confirm the rooms again. Two copies of the same backup may share
an installation ID. Keep only one such copy connected. A copy that signs in on its own does not get the connection of the original.
A complete copy that includes kombify's settings cannot be told apart from it, so remove kombify from the copy without disconnecting
the original: start the copy without internet access and remove kombify there.

## Rooms

You choose in kombify which system leads the rooms of your home. If it is Home Assistant, its floors and areas are the rooms of
kombify too. A room you create or rename in kombify is then created or renamed in Home Assistant. kombify never deletes a floor or an
area. To change one that already exists, kombify needs its Home Assistant ID. If Home Assistant considers a new name taken,
choose another name or link the existing room first.

Names such as “Office (upstairs)” keep their punctuation. When adding or renaming a room or floor, use a visible name
without angle brackets, backticks, links in Markdown or invisible formatting such as a joiner in a combined emoji.
If you only change the floor of a room, kombify leaves its Home Assistant name alone.

Before the first change, kombify checks a local Home Assistant backup from the last 24 hours. It reads the saved settings
on this device. If it finds no usable copy, Home Assistant makes a local backup of your settings. This backup leaves out
the history database. Keep your usual backups for that history. Wait for the backup to finish and confirm the change again.
If the check fails, check free space and the backup settings in Home Assistant and create a fresh local backup.
Only relative symbolic links to ordinary files included in the saved settings are supported. Links to folders, other
links, missing or excluded files, or files outside those settings block room changes. Replace them with ordinary files.
Keep separate copies of files reached through relative links too. Home Assistant can skip those links during a restore.
If an older Supervisor cannot finish a backup download, check the connection and restart Core before trying again.
kombify never restores or deletes a backup. If kombify leads, it changes no floor and no area.

## Pictures, films and sound

The Companion can put a public `https` address on a player. Select players again after this update. A selected player may
first leave a group. If it leads a group with other players you did not select, kombify skips it. A fixed group in Music
Assistant can still play as a whole. If a command goes unanswered, check the player before trying again.

| Player in Home Assistant | Shows |
| --- | --- |
| Google Cast, DLNA | pictures, films, sound (a speaker: sound) |
| Fully Kiosk, Kodi, Roku | films, sound |
| Sonos, Music Assistant, ESPHome, HEOS, Bluesound, Squeezebox and other speakers | sound |

The integrations for LG webOS, Samsung, Philips, Panasonic, Sony Bravia and Android TV Remote cannot show a web address. Such a TV
works once Home Assistant has it as a Google Cast or DLNA player too. Addresses inside your home network are refused.

## Remote control

If Home Assistant has the remote control of a TV or streaming box, kombify can press its keys: arrows, OK, back, home, menu,
playback, channels, volume, digits and the coloured keys. It offers a key only where the integration really has it.

| Integration | Keys |
| --- | --- |
| Android TV Remote, Samsung, LG webOS, Philips, Vizio | all or almost all |
| Sony Bravia, Roku, Apple TV, Android Debug Bridge (Fire TV) | arrows, playback and a part of the others |

A TV that is off can be switched on only if its integration offers this in Home Assistant. For LG webOS, add an action that turns
the TV on in Home Assistant first. Other remote controls, such as Harmony, Broadlink or infrared, are never used, because they can
switch any appliance.

## What stays in your home

Home Assistant connects out to kombify; you open no port. These stay at home:

- the sign-ins and access tokens of Home Assistant,
- what your players play, except for what kombify put there,
- where a person is: kombify learns only home or away,
- the pictures of your cameras.

kombify receives:

- what you say to the assistant, as a recording that is turned into text, and the text of the answer that is spoken,
- the name of your home, and when kombify asks for its state, the names, rooms and states of the devices,
- a reference derived from the ID of this Home Assistant, so that another home with identical device names stays separate,
- for matching devices between systems, the manufacturer's name, model, serial number, device IDs and hardware addresses
  when available,
- of your players and TVs: whether they are on, muted, shuffled or repeated, the inputs or apps they can be switched to and the
  one that is selected, and the keys of their remote control,
- the names, models and software versions of your voice devices and a reference derived from each voice device's address.

Home Assistant keeps your kombify sign-in in its own storage.

## Update

Home Assistant shows a new version together with its other updates. Install it, then restart Home Assistant.

If you update Home Assistant to a version this integration does not support yet, kombify only shows the states of your devices.
Switching, playing, camera pages, the assistant with its voice and finding new voice devices pause until you install a version of
kombify that supports it. A notice in Home Assistant says so.

## Remove

1. Under **Settings > Devices & services > kombify**, delete the integration. That disconnects this home from your kombify account,
   ends the sign-in and removes the kombify assistant. If it was the assistant of your home, the one before it takes over.
2. Uninstall kombify in the Marketplace, or remove it in HACS. Restart Home Assistant when it asks for it.

kombify first checks that the connection belongs to this Home Assistant, so that deleting the integration in a copy does not
disconnect the original or sign it out. If kombify cannot be reached or cannot confirm this, or if the home is not connected,
the connection and the sign-in stay. Home Assistant writes this to its log. If it is not a copy, disconnect the home in Companion
Studio. That ends the connection. The sign-in stays then, because only this Home Assistant could end it and no longer has it. A
backup you made before can still hold it. It expires once nothing has used it for a long time.

### Disconnect from Companion Studio

You can also disconnect this home in Companion Studio. Your agents and your Companion then lose access through this connection right
away. If your Home Assistant is also connected through Homelab, that access stays.

Your Home Assistant then signs out of kombify by itself, but only when it is online and the connection was set up with version 0.1.11
or later. Its kombify assistant stops then too, and Home Assistant asks you to sign in again. Otherwise it stays signed in for now.
Your other kombify devices stay signed in.

## Help

If something does not work, look under **Settings > System > Repairs** first: kombify says there what is missing. For everything else
there is [kombify support](https://kombify.io/support). Please report security problems as described in [SECURITY.md](SECURITY.md).

## License

[Apache License 2.0](LICENSE). The kombify name and logos are trademarks, see [NOTICE](NOTICE).
