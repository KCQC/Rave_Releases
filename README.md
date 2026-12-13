# Rave firmware releases

This is where firmware updates for the **Rave Desktop Audio Visualizer** by KCQC are published. Rave is a small LED display
that turns the music in the room into moving light, and also shows the time. Its firmware is the software that runs on it: new
versions add features and fix problems.

Every version is on the [Releases page](https://github.com/KCQC/Rave_Releases/releases), newest first. This repository holds
only the releases and these instructions, no source code.

## What's in a release

| File | What it is |
|---|---|
| `Rave-25-VERSION.bin` | The firmware for model Rave-25 |
| `Rave-25-VERSION-object-files.zip` | For relinking the firmware under the GNU LGPL (see [Open-source software](#open-source-software)). You don't need it to update your display |
| `open-source-notices.html` | The copyright notices and licenses of the open-source software in the firmware |

Each release's description says what changed. A release marked **Pre-release** is a test version: install it only if you've
been asked to.

## Which file do I need?

The file name starts with your display's model, then the version: `Rave-25-1.2.0.bin` is version 1.2.0 for model Rave-25.

To see your display's model and the version it runs now, open its settings page (below) and go to **Setup**. The
**Update firmware** card shows a line like *Version 1.2.0, model Rave-25*.

## Updating the firmware

An update takes a few minutes. Your settings, your colors and your Wi-Fi are kept.

### 1. Download the update first

On the phone, tablet or computer you'll use for the update, open the
[Releases page](https://github.com/KCQC/Rave_Releases/releases) and download the `.bin` file for your model from the newest
release (under **Assets**). Don't unzip or rename it.

Download it before you go on: if you connect to the display's own Wi-Fi network in the next step, your device has no internet
while it's connected.

On an iPhone or iPad, the file goes to the **Files** app, in **Downloads**.

### 2. Open the display's settings page

**If your display is on your home Wi-Fi:** on a device on the same Wi-Fi, open the display's address in a web browser. The
display shows its address, a set of numbers with dots, for 8 seconds each time it's plugged in. On most phones and computers
you can also use the name ending in `.local` that the Setup page shows.

**If your display uses its own Wi-Fi network:** the screen shows the network's name and its 8-digit password, both unique to
your display. On your device, open the Wi-Fi settings and join that network with that password. The settings page opens by itself;
if it doesn't, open a web browser and go to `http://192.168.4.1`. To see the name and password again, unplug the display and
plug it back in.

### 3. Install the update

1. On the settings page, open **Setup** and find the **Update firmware** card.
2. Tap **Choose a file** and pick the `.bin` file you downloaded. Its name appears on the button.
3. Tap **Install**. A bar shows the progress. Keep the display plugged in and the page open.
4. The page says *Installed. The board is restarting...*, and the display restarts by itself.
5. When it's back, the page reloads and says *Update finished. Now running version ...* with the new version.

If you were on the display's own network, your device may leave it while the display restarts: join it again, then reload the
page.

### If something goes wrong

- **"This file is for a different model. Nothing was changed."** The file isn't a Rave firmware file for your display. Check
  your model on the Setup page and download the `.bin` file whose name starts with it.
- **Choosing a file does nothing.** The page is open in the small window a phone uses for signing in to a Wi-Fi network, which
  can't open files. Open `http://192.168.4.1` (or the display's address) in your normal web browser instead.
- **"The update was interrupted."** Reload the page and check the version on the Setup page. If it hasn't changed, the update
  didn't install and your display runs as before: try again, with your device close to the display.
- **The page doesn't come back after the restart.** Wait a minute, rejoin the display's network if you were on it, and reload
  the page. If the display's screen stays dark, unplug it for a few seconds and plug it back in.

Older versions can be installed the same way, if a new version gives you trouble.

## Open-source software

The firmware includes open-source components. Their copyright notices and licenses are attached to each release
(`open-source-notices.html`) and are on the display's settings page: **Setup > Update firmware > open-source licenses**.

The firmware includes the Arduino core for ESP32, licensed under the GNU Lesser General Public License 2.1, which gives you the
right to change that library and relink the firmware with your changed version. Each release's
`Rave-25-VERSION-object-files.zip` is for this: the firmware's object files, the exact commands that link them, and
instructions. The library's source code is at https://github.com/espressif/arduino-esp32.
