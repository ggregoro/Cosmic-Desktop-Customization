# Rice Toolkit for COSMIC™

*Looks and tools for the COSMIC™ desktop (repository:
`Cosmic-Desktop-Customization`).*

Six ready-made looks ("rices") for the [COSMIC](https://system76.com/cosmic)
desktop, and one script that installs or removes any of them.

| Milky Way | Osaka Jade | Onyx | Glowing City | Violet Tide | Downtown |
|---|---|---|---|---|---|
| ![Milky Way desktop](rices/milky-way/screenshots/desktop.png) | ![Osaka Jade desktop](rices/osaka-jade/screenshots/desktop.png) | ![Onyx desktop](rices/onyx/screenshots/desktop.png) | ![Glowing City desktop](rices/glowing-city/screenshots/desktop.png) | ![Violet Tide desktop](rices/violet-tide/screenshots/desktop.png) | ![Downtown desktop](rices/downtown/screenshots/desktop.png) |

| Rice | Look | Changes |
|---|---|---|
| [`milky-way`](rices/milky-way/README.md) | Milky Way wallpaper, blue accent, Yaru theme and icons; made for the Bottom dock only layout | Colors, corners, wallpaper, theme and icons |
| [`osaka-jade`](rices/osaka-jade/README.md) | Green neon city wallpaper, jade accent; made for the Top bar + fixed dock layout | Colors, corners and wallpaper |
| [`onyx`](rices/onyx/README.md) | Pure black with a purple accent, dark street wallpaper | Colors, corners and wallpaper |
| [`glowing-city`](rices/glowing-city/README.md) | Pure black with grey accents, blue neon city wallpaper | Colors, corners and wallpaper |
| [`violet-tide`](rices/violet-tide/README.md) | Dark slate-purple with a pink-lavender accent, purple sunset-over-water wallpaper, see-through terminal | Colors, corners, wallpaper and terminal opacity |
| [`downtown`](rices/downtown/README.md) | Near-black with a lavender-blue accent, Shanghai at night from above wallpaper, pink-red and gold warnings | Colors, corners, wallpaper, icons and terminal opacity |

Every rice uses the same 2 px corners on windows and controls, so switching
rices never changes the shape. For rounder corners, pick another roundness in
Settings > Desktop > Appearance after applying a rice.

## Requirements

- A working COSMIC desktop on Pop!_OS, Arch Linux, Fedora (COSMIC Spin) or
  openSUSE Tumbleweed. On openSUSE Tumbleweed the panel applets are an older
  version that reads an older theme format, so the script also writes that
  format there (it needs `python3`). Without it the top bar keeps COSMIC's
  default cyan accent and round workspace buttons.
  Other distros running COSMIC should work too; if the top bar keeps the
  default cyan accent, [open an issue](https://github.com/ggregoro/Cosmic-Desktop-Customization/issues).
- `git`, to download this repo.

| Rice | Pop!_OS (`apt`) | Arch (`pacman`) | Fedora (`dnf`) | openSUSE (`zypper`) | Newer Settings (Pop!_OS) |
|---|---|---|---|---|---|
| `milky-way` | tested | tested | tested | tested | tested |
| `osaka-jade` | tested | tested | tested | tested | tested |
| `onyx` | tested | tested | tested | tested | tested |
| `glowing-city` | tested | tested | tested | tested | tested |
| `violet-tide` | tested | tested | tested | tested | tested |
| `downtown` | tested | tested | tested | tested | tested |

"Newer Settings" means COSMIC Settings with theme bundles; see
[Newer COSMIC Settings](#newer-cosmic-settings-theme-bundles).

## Install

### 1. Get the repo

```bash
# Pop!_OS
sudo apt install git

# Arch
sudo pacman -S git

# Fedora
sudo dnf install git

# openSUSE
sudo zypper install git
```

```bash
git clone https://github.com/ggregoro/Cosmic-Desktop-Customization.git
cd Cosmic-Desktop-Customization
```

### 2. Install the dark GTK theme (optional)

Older GTK3 apps ignore COSMIC's dark mode and stay light unless the
`adw-gtk3-dark` theme is installed. The rice still applies without it.

```bash
# Arch
sudo pacman -S adw-gtk-theme

# Fedora
sudo dnf install adw-gtk3-theme
```

Pop!_OS and openSUSE have no package for it. Download the latest `adw-gtk3v*.tar.xz`
from the [adw-gtk3 releases page](https://github.com/lassekongo83/adw-gtk3/releases)
and unpack it into your themes folder:

```bash
mkdir -p ~/.local/share/themes
tar -xf ~/Downloads/adw-gtk3v*.tar.xz -C ~/.local/share/themes
```

GTK3 apps installed as Flatpaks need the Flatpak copy of the theme as well
(any distro):

```bash
flatpak install flathub org.gtk.Gtk3theme.adw-gtk3-dark
```

### 3. Install the extras your rice needs

`milky-way` uses the Yaru theme ([commands](rices/milky-way/README.md#extras)).
`osaka-jade`, `onyx` and `glowing-city` need nothing extra.
[`violet-tide`](rices/violet-tide/README.md#extras) and
[`downtown`](rices/downtown/README.md#extras) have optional terminal
colors to import by hand.

### 4. Apply the rice

```bash
./switch-rice.sh --list
./switch-rice.sh osaka-jade
```

The script:

1. Saves your current COSMIC settings to a dated folder under
   `~/.config/cosmic-backups/`.
2. Copies the rice's wallpaper, if it has one, to `~/Pictures`.
3. Copies the rice's settings into `~/.config/cosmic`.
4. Turns on dark mode and sets the GTK theme (and the icon theme, for
   `milky-way` and `downtown`).
5. Leaves the panel, dock and wallpaper to redraw themselves: they watch
   their settings, so the change shows at once without restarting them.
   Usually no logout is needed, but on Pop!_OS and Fedora some settings
   (such as the accent color, corners or icons) may only show after
   logging out and back in.

Run it again with another name to switch rices. A rice never touches your
panel, dock, applets or pinned apps; for those, see Panel layouts below.

### Newer COSMIC Settings (theme bundles)

Newer versions of COSMIC Settings (on Pop!_OS since November 2026, and
coming to the other distros) keep each look as a **theme**: a card under
Settings > Appearance that holds the colours, corners, icon theme and
wallpaper. The script notices these versions and also:

- installs the rice as a theme card and switches to it, so you can go back
  to it from Settings > Appearance at any time (if Settings is open, close
  and reopen it to see the new card);
- sets the wallpaper and icon theme where the newer COSMIC reads them;
- leaves **your own settings** alone: window border size, gaps between
  tiled windows and frosted glass (see below).

On older versions (COSMIC 1.11.0 and earlier) nothing changes.

You can also install just the look, without the script: build the theme
files and import one in Settings > Appearance > **Import**:

```bash
./build-bundles.py            # writes bundles/<rice>.zip (and <rice>-light.zip)
```

A theme file carries the colours, corners, icon theme name and wallpaper.
It does not carry panel layouts, the GTK theme, terminal colours or keys;
use the script for those.

#### Your own settings

With the newer Settings, these stay as you set them, whichever rice or
theme you switch to. Change them in Settings > Appearance:

- **Active window hint size** (the border around the focused window) and
  **Gaps around tiled windows**: under *Window management*.
- **Frosted glass** (blur behind the panel, applets, launcher and windows):
  under *Frosted glass*. It is on by default on new installs and uses
  more graphics power; on older hardware, switch the parts off if the
  desktop feels slow, or tick **Frosted glass off** in the rice picker
  (`./switch-rice.sh <rice> --frosted-off`) to switch them all off.

## Panel layouts (optional)

Any rice can be combined with a panel layout. Without one, your panel and
dock stay exactly as they are.

| Layout | What you get |
|---|---|
| `top-bar-autohide-dock` | Top bar + autohide dock: a thin top bar and a dock at the bottom that hides when a window overlaps it; both see-through (30% opacity), dock stretched to the screen edges |
| `top-bar-fixed-dock` | Top bar + fixed dock: the same top bar, and a dock that always stays on screen; windows stop above it (made for `osaka-jade`) |
| `bottom-dock` | Bottom dock only: no top bar; one dock across the full width holds everything, like KDE (made for `milky-way`) |

Every dock floats a little above the bottom edge. With a top bar the dock
is 75% opaque and normal size; Bottom dock only is 50% opaque and small. The top bar never floats or hides. For other changes, such
as the dock's "Automatically hide" switch, use COSMIC Settings.

With a top bar, the bar has COSMIC's numbered workspaces and clipboard on
the left, the clock and calendar in the middle, and tray, tiling, sound, Bluetooth,
network, battery, notifications and power on the right; the dock holds the
launcher and your pinned apps. Bottom dock only has the app library,
launcher, pinned apps and minimized windows on the left, numbered
workspaces in the middle, and clipboard, tray, tiling, sound, Bluetooth, network,
battery, notifications, clock and power on the right. Your pinned apps
themselves are never changed.

```bash
./switch-rice.sh milky-way --layout bottom-dock   # rice and layout together
./switch-rice.sh --layout top-bar-fixed-dock      # layout only
./switch-rice.sh --restore                        # undo either
```

A layout replaces the applets on your panel and dock, so `--restore` is the
way back to your own.

The clipboard is the Clipboard Manager add-on from the COSMIC Store
(COSMIC's own Flatpak repository, not Flathub). If it isn't installed, it
is left out and the switch says so. Install it and apply the layout again
to get it:

```bash
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --if-not-exists --user cosmic https://apt.pop-os.org/cosmic/cosmic.flatpakrepo
flatpak install --user cosmic io.github.cosmic_utils.cosmic-ext-applet-clipboard-manager
```

The first line is needed where Flathub is set up for the whole system
only (as on CachyOS): the add-on needs a base runtime from Flathub, and
without a Flathub for your user the install stops with "requires the
runtime org.freedesktop.Platform ... which was not found". Where Flathub
is already there for your user, the line does nothing.

Every other applet in the layouts comes with COSMIC. Other add-ons from the
COSMIC Store (weather, workspace icons and others) are up to you. Note that
COSMIC Settings cannot add or move most of them, because their packages
do not mark them as panel applets.

## Uninstall

Put back the settings you had before the last switch:

```bash
./switch-rice.sh --restore
```

Each switch makes its own backup. The script keeps the oldest one, which
holds your settings from before the first rice, and the newest 10; older
ones in between are removed. To go back further, name the backup folder:

```bash
ls ~/.config/cosmic-backups
./switch-rice.sh --restore 20260101-120000
```

The restore puts back your COSMIC settings, dark-mode setting, GTK theme and
icon theme. It leaves the wallpaper images in `~/Pictures` and any packages
you installed; remove those yourself if you no longer want them. Package
removal commands are in each rice's README.

## Rice picker (optional)

A window for choosing a rice: the rices are
shown as cards with a screenshot; pick one to see it large with what it
changes, then Apply (or Enter, or a double-click; a single click only
shows it). The Layout menu next to Apply picks a
[panel layout](#panel-layouts-optional) to apply with the rice; it starts
on "Keep mine", remembers your last choice, and shows the layout each
rice was made for. "Keep mine" leaves the panel and dock as they are
now, so after trying a layout it does not bring your own back: "Undo last
switch" (`./switch-rice.sh --restore`) does that. It goes back to the
settings from before the last switch and sets the Layout menu back to
"Keep mine". Ticking **Frosted glass off** also switches off the blur
behind the panel, applets, launcher and windows when you apply (lighter
on older hardware); it is remembered too, and Undo puts back what you
had. Left unticked, frosted glass stays as you set it.
Keys: arrows to move, Enter to apply, Esc to close.

`milky-way` sets the Yaru theme for GTK apps, so the picker window itself
turns Yaru's orange and green while it is applied. Any other rice sets the
dark theme (`adw-gtk3-dark`) back.

It needs GTK 4 for Python:

```bash
# Pop!_OS
sudo apt install python3-gi gir1.2-gtk-4.0

# Arch
sudo pacman -S python-gobject gtk4

# Fedora
sudo dnf install python3-gobject gtk4

# openSUSE
sudo zypper install python3-gobject typelib-1_0-Gtk-4_0
```

Then, from the repo folder:

```bash
./rice-picker.py --install    # adds Rice Picker, with its icon, to the app list (Utilities)
./extra-keys.sh --apply     # optional: opens it with Super+Shift+Ctrl+Space
./rice-picker.py --remove     # takes it out of the app list again
```

If you installed it before the icon existed, run `--install` again; the
new icon may only show in the App Library and dock after logging out and
back in. `--install` links `~/.local/bin/rice-picker` to this repo, so keep the
repo where it is (or run `--install` again after moving it). The
screenshots are previews: on every system some parts may only show
after logging out and back in, and the picker reminds you.

Tested on Arch Linux, Pop!_OS, Fedora, openSUSE Tumbleweed and CachyOS
(COSMIC), including the Layout menu.
After a layout change or an Undo, the panel sometimes needs a log out to
look right; the picker reminds you.

## Extra shortcuts (optional)

A few extra keyboard shortcuts for opening apps and the rice picker.
They work with any rice, or none.

| Key | Opens |
|---|---|
| `Super+Return` | Terminal |
| `Super+Shift+Return` | Web browser |
| `Super+Shift+B` | Web browser |
| `Super+Shift+F` | File manager |
| `Super+Shift+Ctrl+Space` | Rice picker (see below; install it first) |

COSMIC does not use any of these keys, so none of its own shortcuts
change: `Super+T`, `Super+B` and `Super+F` still work as before.

```bash
./extra-keys.sh --apply     # add them
./extra-keys.sh --remove    # take them away again
```

Any shortcuts you set yourself are kept. If you already use one of
these keys for something else, the script changes nothing and
tells you. `--remove` puts your shortcuts file back as it was, unless
you changed shortcuts in Settings since; then remove the keys there by
hand. If you added the keys before the rice picker key existed,
run `--apply` again to add it. The rice switch and its `--restore` do not touch these
keys. If a key does nothing at first, log out and back in.

Tested on Pop!_OS (with a shortcut of its own already set).

## Troubleshooting

**The panel, dock or wallpaper still shows the old look.** Restart them:

```bash
pkill -x cosmic-panel
pkill -x cosmic-bg
```

COSMIC starts both again, but it counts each restart as a crash and waits
twice as long every time until you log out, so after a few restarts the
wallpaper can stay grey for a minute or more. Logging out and back in is
the better fix, and also the one to use if only the window borders are
wrong.

**The top bar or dock looks wrong after a layout change or an Undo.** The
panel does not always redraw cleanly: on Pop!_OS a removed top bar can
stay on screen, and on Arch and openSUSE an old bar has stayed next to
the new one.
Your settings are already right; log out and back in and the panel
draws them properly. The switch reminds you whenever the panel changed.

**The window border is a different color from the accent.** Every rice
clears a saved window border color so the border follows the accent;
log out and back in for it to show. `--restore` brings your old border
color back.

**A panel applet is missing.** The panel layout lists an applet that is
not installed, so it was left out. Install it (see
[Panel layouts](#panel-layouts-optional)) and apply the layout again.

**Do not delete or move `~/.config/cosmic` while COSMIC is running.** COSMIC
rewrites the folder as you remove it and the result is a mix of old and
default settings. Use `./switch-rice.sh --restore`, which copies files back
in place.

## How this was made

This project is AI-assisted. The idea, the testing and the decisions are
mine; the code and most of the documentation were written by Claude,
Anthropic's AI assistant, using Claude Code. I tested it on my own
machines before publishing, but I'm not a professional software
developer, so please read any script before you run it, and open an
issue if something is wrong.

My own work here is under the license in `LICENSE`. Third-party material
(wallpapers, fonts, code from other projects) keeps its own license and
is credited in this README where the source is known. If something isn't
credited correctly, open an issue and I'll fix or remove it.

## Wallpaper credits

- `milky-way`: photo by
  [Jeremy Thomas on Unsplash](https://unsplash.com/photos/blue-and-purple-galaxy-digital-wallpaper-E0AHdsENmDg)
  (Unsplash License).
- `osaka-jade`: from the Osaka Jade theme in
  [Omarchy](https://github.com/omacom/omarchy) (MIT License, copyright
  David Heinemeier Hansson; its license text is in
  [`LICENSE-OMARCHY`](LICENSE-OMARCHY)).
- `onyx`: from the [Onyx](https://github.com/ggregoro/onyx) theme.
- `glowing-city`: a blue-tinted edit of the `osaka-jade` wallpaper.
- `violet-tide`: four photos from Unsplash (Unsplash License), by Engin
  Yapici, Artiom Vallat, Loris Boulinguez and Vishnu K R.
- `downtown`: photo by
  [Francois Hoang on Unsplash](https://unsplash.com/photos/high-angle-photography-of-city-during-nighttime-MFYlCoSm-0o)
  (Unsplash License), Shanghai at night.

## License

Rice Toolkit for COSMIC™ is MIT licensed — see [`LICENSE`](LICENSE). The
wallpapers keep their own licenses (see Wallpaper credits above); the
Omarchy one is covered by [`LICENSE-OMARCHY`](LICENSE-OMARCHY).
