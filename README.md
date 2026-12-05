# Glance Music

A small music HUD and remote for Even Realities glasses (G1/G2). It shows what's playing at the top of your view and lets you control it with taps and swipes on the glasses or the ring, so you don't have to take your phone out.

It comes in two parts that work together:

- **Glance Music**: the plugin that runs on your glasses (get it from the EvenHub store)
- **Glance Companion**: a small Android app that reads what your phone is playing and passes it to the plugin

The plugin can't see your phone's media on its own, so you need both. Plugin works for Android only.

## Setup

1. Install **Glance Companion** from the [latest release](https://github.com/Munkhu1/Glance-Companion/releases/latest) (APK, Android 8.0 or newer).
2. Open it and allow notification access. Android requires this for any app that reads what's playing. Allow the notification permission too if it asks.
3. Set battery usage for the app to "Unrestricted". The app has a shortcut for this. Without it, Android tends to shut the app down in the background and the glasses lose connection.
4. Install **Glance Music** from the EvenHub store and open it on your glasses.
5. Play something on your phone. It should show up on the HUD within a second or so.

Everything between the phone and the plugin stays on your phone.

## Controls

These are the defaults. You can change all of them from the plugin's phone panel or the glasses settings menu.

| Gesture | Action |
| --- | --- |
| Single tap | Play / pause |
| Swipe up | Previous track |
| Swipe down | Next track |
| Double tap | Open menu |

Inside menus, swipe moves the selection, a single tap picks, and a double tap goes back. A double tap on the main menu exits the plugin.

Each gesture can be set to play/pause, next, previous, seek forward or back, volume up or down, show/hide the HUD, open the menu, or nothing. There are also three presets (Tracks, Seek, Volume) if you don't want to set each one yourself.

## What it does

- Shows the title, artist, a progress bar and the time. Works with hour-long tracks and live streams.
- Six layouts: Compact, 2-Line, Card, Minimal, Bottom and Focus. Pick one in Settings → Template on the glasses, or in the phone panel, which has a preview.
- Top bar with clock, weather, glasses battery and phone battery. Each one can be turned off.
- Seek in steps of 5, 10, 15 or 30 seconds.
- Volume changes show up on the HUD. Your phone's own volume popup is off by default so it doesn't keep appearing while you wear the glasses. There's a switch for it in the companion app.
- The HUD hides itself after 4 or 8 seconds, or you can keep it on. There's also an option to make the first tap only wake the HUD, so you don't skip a track by accident.
- If you have more than one media app open, the companion app lets you choose which one the glasses follow.
- Both apps check for updates. Plugin updates come through EvenHub. For the companion app, you'll get a banner that opens the download page in your browser.
