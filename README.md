<h1 id="waterline">
  <picture>
    <source media="(max-width: 650px) and (prefers-color-scheme: dark)" srcset="docs/readme/cover-mobile-dark.jpg">
    <source media="(max-width: 650px)" srcset="docs/readme/cover-mobile-light.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/cover-dark.jpg">
    <img src="docs/readme/cover-light.jpg" alt="Waterline: a phone dashboard for Home Assistant, shown as the home screen and the Lights sheet">
  </picture>
</h1>

**Waterline is a phone dashboard for Home Assistant.** The first line of the home screen tells you whether the doors are locked, whether the alarm is on, and how many lights are still on. Tap anything to act on it. Every other screen is a sheet that slides over the home screen: lights, security, climate, music, scenes and cameras. It follows your phone's light or dark mode.

It's the dashboard I use every day, rebuilt here around a sample home so you can drop in your own devices.

| Stage | Runs on | Tested | License |
| --- | --- | --- | --- |
| Live, my everyday dashboard | Home Assistant 2026.10+ and eight HACS cards | Home Assistant 2026.11.2 with sample devices | MIT |

**[Set it up](#quickstart)** · [Full setup guide](SETUP.md) · [Guide on forkthis](https://forkthis.ai/docs/waterline-home-assistant/)

<a id="whats-on-each-screen"></a>

## What it can do

| Screen | What you can do |
| --- | --- |
| **Home** | A greeting that sums up the house ("Doors locked, alarm off, 5 lights on"). The weather card shows outside and inside temperature, what the thermostat is doing and the time of sunset, and its colors change for day, golden hour and night. Below it are six favorite tiles, room tiles with a power button, and a bar with what's playing. |
| **Lights** | Chill, Sleep and Party buttons. Four room tiles that count lights ("2 of 3 on"), plus More lights for bedrooms, halls, offices and dining. **On now** lists every light that's on, each with a brightness slider. A light you just switched off stays on the list for five minutes, so you can turn it back on. |
| **A room** | A photo of the room, an All switch, and a slider for each light. |
| **Security** | Disarm, arm Home or arm Away. Both locks with their battery level. Every door with when it last opened or closed. Smoke, CO, glass break and water leak sensors in one row, and a list of sensor batteries that are running low. |
| **Climate** | Two thermostats with separate heat-to and cool-to setpoints and mode buttons. Air quality (CO₂, VOC, radon, PM2.5) for two rooms, with a warning when a monitor's battery is low. |
| **Music** | Album art, playback controls and volume. Tap speakers to add them to the group or take them out. Hold one to move the music there. Playlists start on whichever speakers are selected. Search for a song, album or playlist and tap a result to play it. |
| **Scenes** | Mood scenes that show when each was last used ("Set 2 days ago"). Color scenes for each outdoor light, and whole-house buttons. |
| **Cameras** | One large view with ten thumbnails underneath. A badge shows the latest detection ("Person · Now", "Vehicle · 9m"). Tap a thumbnail to make it the large view. Below the grid are quick buttons for the porch light, driveway light, floodlight, patio light and front door. |

The tab bar at the bottom opens Lights, Security, Music and More. Kiosk Mode hides Home Assistant's own header and sidebar, and the button in the top-right corner gets you back to them.

## See it

<details>
<summary>See every screen in light and dark</summary>

| | Light | Dark |
| --- | --- | --- |
| Home | <img src="docs/screens/home-light.jpg" width="220" alt="Home screen in light mode"> | <img src="docs/screens/home-dark.jpg" width="220" alt="Home screen in dark mode"> |
| Lights | <img src="docs/screens/lights-light.jpg" width="220" alt="Lights pop-up with room tiles and the On now list"> | <img src="docs/screens/lights-dark.jpg" width="220" alt="Lights pop-up in dark mode"> |
| Kitchen | <img src="docs/screens/lights-kitchen-light.jpg" width="220" alt="Kitchen pop-up with photo, All switch and three light sliders"> | <img src="docs/screens/lights-kitchen-dark.jpg" width="220" alt="Kitchen pop-up in dark mode"> |
| More lights | <img src="docs/screens/lights-more-light.jpg" width="220" alt="More lights grouped by bedrooms, halls and garage, offices and dining"> | <img src="docs/screens/lights-more-dark.jpg" width="220" alt="More lights in dark mode"> |
| Security | <img src="docs/screens/security-light.jpg" width="220" alt="Security pop-up with alarm, locks, doors and safety sensors"> | <img src="docs/screens/security-dark.jpg" width="220" alt="Security pop-up in dark mode"> |
| Climate | <img src="docs/screens/climate-light.jpg" width="220" alt="Climate pop-up with two thermostats and air quality"> | <img src="docs/screens/climate-dark.jpg" width="220" alt="Climate pop-up in dark mode"> |
| Music | <img src="docs/screens/music-light.jpg" width="220" alt="Music pop-up with art, controls, speakers and playlists"> | <img src="docs/screens/music-dark.jpg" width="220" alt="Music pop-up in dark mode"> |
| Scenes | <img src="docs/screens/scenes-light.jpg" width="220" alt="Scenes pop-up with moods and outdoor color scenes"> | <img src="docs/screens/scenes-dark.jpg" width="220" alt="Scenes pop-up in dark mode"> |
| Cameras | <img src="docs/screens/cameras-light.jpg" width="220" alt="Cameras pop-up with a large view and nine thumbnails"> | <img src="docs/screens/cameras-dark.jpg" width="220" alt="Cameras pop-up in dark mode"> |

</details>

The screenshots come from a test instance with sample devices and a made-up user called Alex. The room photos and camera images are AI-generated stand-ins, not a real house.

## Quickstart

<a id="requirements"></a>

### Requirements

- Home Assistant **2026.10 or newer**. Tested on 2026.11.2.
- These frontend cards, installed through [HACS](https://hacs.xyz/):

| Card | Used for | Tested version |
| --- | --- | --- |
| [button-card](https://github.com/custom-cards/button-card) | Nearly every tile, header and list row | 7.0.1 |
| [Bubble Card](https://github.com/Clooos/Bubble-Card) | The pop-up sheets | 3.4.3 |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | Light sliders and speaker volume | 5.3.0 |
| [layout-card](https://github.com/thomasloven/lovelace-layout-card) | The phone-width grid | 2.4.7 |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Styling, plus `custom:mod-card` | 4.2.1 |
| [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) | The On now list | 1.16.1 |
| [state-switch](https://github.com/thomasloven/lovelace-state-switch) | Swapping the volume slider per speaker | 1.9.6 |
| [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode) | Hiding the header on phones | 16.0.0 |

Optional: [Music Assistant](https://music-assistant.io/). The `_ma` players handle playlists, search and moving music between speakers. Without it, play, pause, skip and volume still work on your regular speakers.

### Install

1. **Install the eight cards** above in HACS, then refresh the app or browser.
2. **Add the helpers.** Copy [`packages/waterline.yaml`](packages/waterline.yaml) to `/config/packages/` and restart. It adds the two dropdowns the Music and Cameras pop-ups use and the three scripts behind the Alarm, Chill and holiday buttons. Its last lines explain how to add the Time & Date sensor that keeps the greeting current.
3. **Copy the room photos.** Put the four images from [`www/waterline/`](www/waterline/) in `/config/www/waterline/`. Replace them with photos of your own rooms whenever you like, keeping the file names.
4. **Point it at your devices.** Copy [`entities.yaml`](entities.yaml) to `my-entities.yaml` and write your own entity ID after each colon. Then run:
   ```bash
   python3 tools/rename.py my-entities.yaml dashboard.yaml > my-dashboard.yaml
   ```
5. **Create the dashboard.** Go to **Settings → Dashboards → Add dashboard → New dashboard from scratch**, with the URL `waterline-home`. Open it, then choose **Edit → ⋮ → Raw configuration editor**. Paste `my-dashboard.yaml` and save.

Open `/waterline-home/home` on your phone. You should see the greeting with your first name, and the light count should match the house. [SETUP.md](SETUP.md) walks through each step, including what to do when your home has fewer rooms or cameras than the sample.

## How it’s built

- **One paste.** The whole dashboard is a single `dashboard.yaml` of about 790 KB. Every card carries its own styles, so there's no theme file to install, and the raw configuration editor handles it fine.
- **Sheets, not views.** The thirteen pop-ups (Lights, each room, Security, Climate, Music, Scenes, Cameras and more) are Bubble Card sheets on the home view, opened by a URL hash such as `#lights`. Closing one puts you back on the home screen.
- **A small helpers package.** `packages/waterline.yaml` adds two dropdowns that remember the selected speaker and camera, and three scripts behind the Alarm, Chill and holiday buttons. The greeting and the "12m ago" times refresh from the Time & Date sensor.
- **A rename step instead of hand edits.** `tools/rename.py` rewrites the sample entity IDs, camera prefixes and on-screen labels from your `my-entities.yaml`, and drops every card, row and list entry for a device you list under `remove:`. It always starts from the original file, so you can run it again after an update.
- **Light on a phone.** Camera tiles use refreshing snapshots rather than ten live streams, which would exhaust the browser's connections. Fonts come from Google Fonts, with the system font as the fallback.

## One design decision

**Sheets instead of pages.** Every screen slides up over the home screen, so closing it puts you back where you started, with the status line still in view. A light you just switched off stays in the On now list for five minutes, in case you tapped the wrong one.

## Make it yours

- **Rename rooms and scenes.** Use the `labels:` section of `my-entities.yaml`. "Family Room" changes to whatever you call that room everywhere it appears.
- **Fewer cameras, doors or speakers.** List the ones you don't have under `remove:` in `my-entities.yaml`. They disappear from every screen, count and list. [SETUP.md](SETUP.md#fewer-devices-than-the-sample) has the details.
- **Colors and fonts.** The palette is a set of `--wl-*` variables at the top of the greeting card, with a light set and a dark set. The headings use Bricolage Grotesque and the body text uses Hanken Grotesk, both loaded from Google Fonts. Swap them for any font you like, or delete the font link to use your phone's system font.
- **Live video.** Camera tiles show snapshots that refresh every few seconds, which keeps ten cameras light on a phone. For live video in the large view, change `camera_view: auto` to `camera_view: live` on the cameras you want streamed. You can also swap in the [WebRTC Camera](https://github.com/AlexxIT/WebRTC) card for low-latency video.
- **Fireplaces.** My own copy also has a Fireplaces pop-up for two Modern Flames fireplaces. Those cards live in their own repo because they need their own integration: [modern-flames-ha](https://github.com/jclark2496/modern-flames-ha).

## FAQ

**A tile says "Custom element doesn't exist."** One of the eight cards isn't installed or isn't loaded. Check HACS, then clear the Companion app's frontend cache under **Settings → Companion app → Debugging**.

**How do I get Home Assistant's menus back?** Tap the button in the top-right corner of the home screen. Admins get a small settings page. Everyone else goes straight to the dashboard settings with Kiosk Mode turned off. You can also add `?disable_km` to the URL.

**A light I turned off is still under On now.** That's on purpose, so a light you switched off by mistake is easy to turn back on. It drops off after five minutes.

## Credits and license

[MIT License](LICENSE). Thanks to the authors of button-card, Bubble Card, Mushroom, layout-card, card-mod, auto-entities, state-switch and Kiosk Mode. Their cards are installed separately and keep their own licenses.

Waterline is an independent community project. It isn't affiliated with Home Assistant, the Open Home Foundation or any of the card authors.

---

<p><img src="docs/readme/fork.svg" width="18" height="18" alt=""> <b>Part of <a href="https://forkthis.ai/">forkthis</a></b> · projects and proofs of concept · <a href="https://forkthis.ai/waterline/">Waterline’s build note</a></p>
