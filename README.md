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
| Players | play, pause, stop, skip, volume |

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

The Companion sees up to 400 entities of a home.

## Pictures, films and sound

The Companion can put a public `https` address on a player. It plays on the players you name: one that plays in a group with others
leaves the group first. Only a fixed group of Music Assistant can still play as a whole.

| Player in Home Assistant | Shows |
| --- | --- |
| Google Cast, DLNA | pictures, films, sound (a speaker: sound) |
| Fully Kiosk, Kodi, Roku | films, sound |
| Sonos, Music Assistant, ESPHome, HEOS, Bluesound, Squeezebox and other speakers | sound |

The integrations for LG webOS, Samsung, Philips, Panasonic, Sony Bravia and Android TV Remote cannot show a web address. Such a TV
works once Home Assistant has it as a Google Cast or DLNA player too. Addresses inside your home network are refused.

## What stays in your home

Home Assistant connects out to kombify; you open no port. These stay at home:

- the sign-ins and access tokens of Home Assistant,
- what your players play, except for what kombify put there,
- where a person is: kombify learns only home or away,
- the pictures of your cameras,
- the hardware addresses of your devices: for a voice device kombify gets an id made from it.

kombify receives:

- what you say to the assistant, as a recording that is turned into text, and the text of the answer that is spoken,
- the name of your home, and when kombify asks for its state, the names, rooms and states of the devices,
- the names, models and software versions of your voice devices.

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

If kombify cannot be reached while you delete the integration, disconnect the home in kombify too.

## Help

If something does not work, look under **Settings > System > Repairs** first: kombify says there what is missing. For everything else
there is [kombify support](https://kombify.io/support). Please report security problems as described in [SECURITY.md](SECURITY.md).

## License

[Apache License 2.0](LICENSE). The kombify name and logos are trademarks, see [NOTICE](NOTICE).
