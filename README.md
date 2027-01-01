# saule-wm

The display server and window manager of [Saule Linux](https://github.com/lauriszz123/saule-linux),
written in Saule.

Apps don't know it exists: when `SAULE_DISPLAY` is set, Shine's
`Window.create` opens the window inside this server instead of on a real
screen. The server gets each window's frames through Shine's `Compositor`,
decides where they go, draws them with their title bars, and sends keys and
clicks to the right one.

- server-side decorations
- tiled (a split tree, i3-style) or windowed as on a Mac, switched with
  Mod+T
- on a tablet, an iPad's home screen, Dock and gestures ([On a
  tablet](#on-a-tablet))
- its own protocol on top of Shine's `Compositor`: no Wayland, no X11
  (apps made for Linux desktops reach it through saule-linux's Wayland
  bridge)

It is one of the three repositories Saule Linux is built from, beside
[saule-linux](https://github.com/lauriszz123/saule-linux) (the system and
the build) and
[saule-linux-apps](https://github.com/lauriszz123/saule-linux-apps) (the
apps); `api/` is the `wmapi` package the apps talk to it with
(both are drawn with saule-uikit: [One interface](#one-interface)). See saule-linux's README, [The
repositories](https://github.com/lauriszz123/saule-linux#the-repositories),
for checking them out together.

## Running

On the desktop, nested in an ordinary window:

```sh
saule run .
```

With the apps of Saule Linux (Settings, About This System) in the launcher
and the system menu, as `make` in saule-linux builds them:

```sh
(cd ../saule-linux && make apps)
SAULE_APPS=../saule-linux/build/apps saule run .
```

An app given after the `.` starts at once: `saule run . path/to/app`.

On Saule Linux the window manager doesn't start apps itself. It runs as
the account that draws the screen and reads the keyboard, and an app it
started would have the same reach. It asks init, which starts the app as
the person's account (`Launcher`, and saule-linux's
`init/src/launcher.rs`): `SAULE_LAUNCHER` names the folder it asks in,
and `SAULE_PERSON` and `SAULE_PERSON_HOME` say whose computer it is and
where their files are, for the account's name in Settings and a
screenshot's place in Pictures. Nested on a desktop none of them is set,
and apps are its children.

The window manager's shortcuts are held with its key, "Mod". On Saule Linux
that is Super, used as a Mac uses Command (Super+Space opens the launcher,
Super+Q quits the app in front, Ctrl+Super+Q locks, Alt+Super+Esc force
quits). Nested in another desktop,
which keeps Super for itself, it is:

| Desktop | Mod | Launcher | Lock | Force quit |
|---|---|---|---|---|
| Windows (and WSL) | Ctrl+Alt | Ctrl+Alt+D | Ctrl+Alt+L | Ctrl+Alt+Esc |
| macOS | Ctrl+Option | Ctrl+Option+D | Ctrl+Option+L | Ctrl+Option+Esc |
| Linux (GNOME, KDE) | Alt | Alt+D | Alt+L | Alt+Shift+K |

Quitting the window manager is Ctrl+Alt+Q on Saule Linux, Mod+Shift+E nested.
The rest are the same everywhere: Mod+arrows, Mod+Shift+arrows, Mod+1…9,
Mod+Shift+1…9, Mod+H/V, Mod+R, Mod+Shift+Space (float), Mod+Shift+Q (close).
Ctrl+Space goes on to the next keyboard layout (Ctrl+Alt+K nested).
The system menu shows the keys in use. `SAULE_WM_KEY=super`, `alt` or
`ctrl+alt` overrides the guess, and `SAULE_LOG=wm.keys=trace` logs every key
the window manager receives, for finding out what a desktop swallows.

## First start

The first time a Saule Linux with a disk starts, the window manager asks
three things, on a card over the blurred desktop: a name for the computer
(its own, as its maker named it, is offered to keep or type over),
its time zone (a search for a city), and the look (an accent and a
wallpaper). Enter goes on, Escape back. Each choice takes effect as it is
made and is kept: the look with the other settings, the name and the zone
as files in `$SAULE_DATA/system`, which Saule Linux's init acts on (naming
the computer and setting its clock take root). The clock in the bar is in
that zone from then on.

It is shown once. `SAULE_WM_SETUP=1 saule run .` shows it anywhere, for
working on it; nested, the zone is kept but nothing acts on it, so the
time stays UTC.

## Logging in and locking

A Saule Linux installed with a password starts at the lock screen: the
time, who the computer is for, and a field for the password. The same
screen is what Lock Screen and sleep leave, without the Restart and Shut
Down it offers before anybody has been let in. The window manager can't
read what is kept of the password; it asks the system whether what was
typed is right (`Session.submit`, `System.unlock`) and waits for the
answer. With no password a click or Enter unlocks.

`SAULE_WM_PASSWORD=word saule run .` stands in for a password anywhere,
for working on the screen: it starts locked, and `word` unlocks it.

Left alone, with no key pressed and the pointer still, the screen dims
and, where there is a password, locks. Dimming is the backlight turned
down to 30% of what it was, in steps over a second and a half, and what
is on the screen blurred a little as that happens (`Dimmer`, with
uikit's `Blur`); a key or the pointer brings both back, faster. Where
there is no backlight a shade as dark is drawn in its place, and where
the processor draws there is no blur. After how long, how dim, and
whether to blur are chosen in Settings → Displays: two minutes to dim
and five to lock unless changed, or never. On Saule Linux's own screen
only; nested, the other desktop does its own. `SAULE_WM_IDLE=5,10` makes
it five seconds and ten, for working on it.

## Tiled or windowed, the Dock, and the app's menu

Windows are arranged one of two ways, switched with Mod+T, from the sun's
menu or in Settings, and remembered:

- **tiled**: each window is given its share of the screen (the split tree);
- **windowed**: every window has its own size and a title bar, is dragged
  about and overlaps the others, as on a Mac. Switching floats every
  window where it stands, and switching back tiles them again, but for
  those that were floated on purpose.

**Minimise** (Mod+M, the yellow button, or the app's menu) puts a window
out of the way in the **Dock**: a strip along the foot of the screen with
the apps there are, a dot under each that has a window open, and the
minimised windows after a divider. Clicking an app brings its window
forward or starts it; clicking a minimised window brings it back. The
Dock can be turned off in Settings.

The **app's name** in the bar is a button, where a Mac has its
application menu: About the app, its Settings if it has any, Minimise,
Float or Tile, Close Window, Force Quit. An app says what it is with
wmapi's `WmApp.describe(name, version, about, settings: true)`; choosing
"Settings…" sends it Ctrl+comma, as a Mac's apps are sent Command+comma.

**Notifications** are cards at the top right for a few seconds
(`WmApp.notify(title, body)`, and the window manager's own: a drive
connected, a screenshot saved). **Screenshots**: Print Screen or
Mod+Shift+S saves the screen as a PNG in `~/Pictures`.

**The screen is recorded** (`ScreenRecording`) from the screenshot
toolbar (Mod+Shift+5), or a tablet's Control Centre: all of it, a window
or a part, with the computer's sound and the microphone if they are
chosen, into `~/Movies`. The red sign in the bar stops it. What encodes is
`ffmpeg`, handed the frames that changed by Shine (`Compositor.record`):
where it is not installed, as on a stick, recording is not offered. Sound
has an encoder of its own (`RecordedSound`), and the two are put together
at the end, or at the next login after a power cut.

**Clipboard history** (`CopyHistory`, Mod+Shift+V, or the clipboard's key
on the touch keyboard): the last 50 texts, pictures and files copied, in
memory only and gone as the session ends. What a password manager marks
as secret is left out.

**Windows open again** after a restart or logging out (`Reopen`), unless
the question that asks first is told not to. They are written down every
few seconds in `~/.config/saule/windows`, for after a power cut. On a
tablet the apps are cards in the switcher, started when one is tapped
(`Asleep`).

A window that loses the keyboard is always told (`Compositor.sendFocus`),
and Shine then lets go of every key it held: a shortcut that takes the
keyboard away would otherwise leave its Ctrl held in the app for good.

## Desktops

There is one desktop at first, and up to sixteen (`Spaces`), as a Mac's
Spaces: + in Mission Control (Control and Up) makes one, the cross on its
picture takes it away, its windows going to the one beside it, and they
are dragged into another order there. They are kept in
`~/.config/saule/desktops` (`service/Desktops.sau`).

From one to the next, the screen slides (`SpaceSlide`):

- three fingers across a touchpad, which the desktops follow
  (`SpaceFingers`), and up for Mission Control, each with a switch in
  Settings › Trackpad;
- Control and Left or Right where windows float, Control, Mod and the
  arrow where they are tiled, held to go on (`SpaceKeys`). Mod and a number goes to that one;
- a window dragged to the screen's edge and held there (`SpaceEdge`), or
  onto a desktop's picture or the + in Mission Control (`MissionDrag`).

Where windows float, an app that fills the screen is a desktop of its own
(`FullSpaces`), just right of the one it was on, and gone with it. The bar
and its numbers do not count it, no window can be put on it but the app's
dialogs, and Mission Control shows it by the app's name, with a way out in
place of the cross. Its page (`FullPages`) lies over the bar, the windows
and the Dock, which are not drawn under it at rest.

There, by the green button (`GreenButton`; with Option held it makes the
window large instead, its sign and name saying so), by Control, Mod and F or
by the app's menu, and back the same way. A window of a fixed size has no full
screen. With the pointer at the top edge the menu bar comes over the app, and
its title bar with the buttons (`FullReveal`), and at the foot the Dock
(`DockReveal`): not with a button held, nor while the app holds the pointer
(`Client.holdsPointer`, a game's). The app is told of no other size for it.
One made so by hand is so again after a restart; one that did it itself, a
video, comes back as a window.

An app opens on the desktop it was asked for on, however long it takes
(`OpensOn`).

A window says which desktop it is on by a number the desktop keeps for
good; the number on the bar is its place in the row.

## Files on the desktop

On a computer with floating windows, what is in `~/Desktop` lies over the
wallpaper. The icons are Files' (saule-linux-apps' `files`, started with
`desktop:`), in a window of its own under all others that is clear between
them (`DeskFiles`, `DeskLayer`). It is started only while the system says
there is something there (`System.deskItems`), or something is asked of or
dragged onto an empty desktop, and ended a minute after the last is gone.
A right click opens `DeskMenu`, whose items are the app's
(`WmApp.contextMenu`) or, on an empty desktop, `DeskMenuItems`. Tiled, and
on a tablet or phone, there are no icons.

## Quick Look

An app that shows files asks for one to be looked at
(`WmApp.quickLook`), says where its icon is, and keeps the keyboard. The
file is drawn by Preview, started with `look:` and kept for half a minute
(`QuickLook`), in a panel that grows out of the icon (`LookPanel`); what is
pressed in it is told to the app. It closes as another window has the
keyboard.

## Windows in motion, and the switcher

A window is not drawn until its app has drawn it once: then it fades in
as it grows the last of the way to its size, and a window that closes
fades out as it shrinks, where it was. Tiled windows glide to their new
places when one opens, closes or floats (`WindowMotion`, `GhostLayer`).
Where the processor draws, windows only fade. `SAULE_WM_SLOW=8` makes the
motions eight times as long, for looking at them.

Mod+Tab brings up the window switcher (`Switcher`): every window's app
icon, the one used last first. Tab steps on while Mod stays held, with
Shift back; letting go of Mod goes to the window picked, and Escape puts
the switcher away.

A tiled window that is floated goes back, tiled again, to where it was
and at the size it had (`Home` in `wm/Workspace.sau`); going to windowed
mode and back restores the whole layout.

What is copied in one app is pasted in another: Shine's display server
keeps one clipboard for all of them.

## On a tablet

Where `SAULE_FORM` is `tablet`, or the system reads the machine as one
(saule-linux's `system/src/form.rs`), it is an iPad's:

- the home screen, a grid of the apps, with the Dock along its foot; a
  swipe down on it brings the search;
- an app fills the screen, the status bar over its top as frosted glass;
- the home bar along the foot (`HomeBar`): a swipe up goes home, a slow
  one or one that stops opens the switcher, a swipe along it goes to the
  app used before, and a short one brings the Dock up over the app;
- Split View (left and right, or top and bottom held upright) and Slide
  Over, from the ••• over an app;
- Notification Centre pulled down from the bar's left and middle, Control
  Centre from its right, its modules opening out when held;
- the on-screen keyboard, up while an app wants typed text;
- the screen turned with the tablet, read from its accelerometer
  (`Rotation`; `wmctl rotate` asks for a turn), and a screenshot taken
  with volume down and the power button.

Apps are told the form as they start (`SAULE_FORM`), and uikit draws them
at an iPad's sizes.

## One interface

The window manager and every app are drawn with one set of pieces,
saule-uikit's, so that a bar, a button, a sidebar or a sheet is the same
wherever it is: its tokens (`Durations`, `Easings`, `Springs`, `Sizes`,
`Space`, `Radius`, `TextRole`) and its components (`Toolbar` with its
`BarButton`s, `Segmented`, `SearchField`, `SourceRow`, `Group` and
`Row`, `Divider`, `EmptyState`, `Sheet` and `Alert`, `Appear`,
`Pressable`, `FocusRing`, `ContextMenu`, `showToast`). The desktop's
look (`SystemLook`, in `wmapi`) sets uikit's colours, glass and motion
settings, so every app follows the theme, Reduce motion and Increase
contrast. What only one app has stays in that app; what two have
belongs in uikit.

**The unified title bar.** A Saule app draws the strip across its
window's top itself: its `Toolbar`, or a strip with only its title
where it has none, with the window's title after the window buttons, as
a Mac's unified toolbar (uikit's `TitleStrip`, Shine's
`Window.setTitleBar`). Under Modern and Aqua the window manager takes
it (`ui/Chrome.sau`), drawing no title bar of its own, only the buttons
over the strip's leading end; dragged where none of the app's controls
is, the strip moves the window, and double-clicked it does what
Settings says a title bar's double-click does. Slate and Retro keep
their own title bars over every window, and other programs' windows
keep the window manager's bar under every theme.

## The size of everything

On Saule Linux's own screen everything is drawn at a scale: 1 a pixel to
a point, 1.5 half as large again. Settings offers the steps from 100% to
200%, and "Automatic", which is how it starts and goes by how many pixels
the screen has (Shine's `Window.setScale`). The window manager lays
itself out in points, so all of it follows; each app is told the scale
(`Compositor.sendScale`, and `SHINE_SCALE` for one just starting) and its
size in the screen's own pixels, and its window is drawn a pixel to a
pixel, so an app's text is as sharp as the bar's at any scale.

## The computer's own keys

The keys with pictures on them act whatever is on the screen, the lock
screen too: volume up, down and mute, brightness up and down, sleep, and
the power button, which asks whether to shut down. A change of volume or
brightness is shown near the bottom of the screen for a moment, as is the
keyboard layout when its shortcut changes it (`ui/Hud.sau`). They are
keys Shine names on Saule Linux; a desktop the window manager is nested
in keeps them for itself.

**Keyboard layouts** are a setting: up to four, by XKB's names (`lt,us`).
The first is typed with when the computer starts; the shortcut goes round
them, and with more than one chosen the bar shows which is in use.
Until Settings has chosen any, the layout the installer was told is used
(`$SAULE_DATA/system/keyboard`).

## What Settings is told

Settings changes the window manager through `wmapi` (`api/`): its own
settings as `WmOptions`, and the computer as `MachineInfo`: the input
devices Shine found (a keyboard, a mouse, a trackpad, each built in or
plugged in), the sound card, the backlight, the network, the battery, the
computer's name and time zone, and whether there is a password. Settings
lists a pane only where there is something for it to be about, and asks
again every second, so plugging a mouse in brings its pane.

Graphics are told whole: every graphics chip the computer has
(`SystemInfo.cards`: its name from the PCI id list, its driver or none,
and whether the screen is on it) and what the screen is drawn by
(`SystemInfo.renderer`, Shine's `Graphics.getRenderer()`; empty when the
processor draws). Settings shows both under Displays, with a warning when
it is the processor.

**When something does not work**: an app that ends with an error, or is
ended by the system, is said in a notification; and Mod+Shift+R (or
Settings, under About) has Saule Linux write a report of the computer to
the USB drive plugged in (`WmSettings.saveReport`).

The same service starts apps for other apps (`launch`): the file browser
asks for the editor with the file to open, or a terminal with the folder
to start in, and the window manager starts it as the launcher would.

## Testing an app without the window manager

An app's tests (`saule test`, uikit's `Tester`) run with no window manager.
`FakeWm.install()` puts a fake in its place for `WmApp`: it keeps what the
app says (its menus, `describe`, minimum size, notifications and asks,
apps started, files dragged out) and says back what a person would do
there:

```saule
local wm = FakeWm.install()
local t = Tester(WeatherWindow(Weather()))
expect(wm.item("Places", "Remove Place").enabled).toBeFalse()
wm.choose("View", "Refresh")
t.settle()
FakeWm.remove()
```

`choose(menu, item)` picks a menu item by the titles shown, and fails the
test for one that cannot be chosen; `answer(title, action, reply?)`
answers a notification; `open(arguments)` and `drop(paths, x, y)` are
the app asked for again and files dropped on it. What it says back
reaches the app at once; a `Tester` shows what that changed once it has
let the app settle. `WmApp` reaches the window manager through `WmLink`,
the few calls it makes, which is what the fake stands in for.

## The bar's right end

Before the clock, as on a Mac: the keyboard layout where more than one
was chosen, the network (Wi-Fi's strength, or a cable),
the sound, and the battery with how full it is. Clicking one opens its
panel: a slider and a switch for the sound; Wi-Fi's switch and the
networks in range, with a field for a password where one is wanted; the
cable's address. The sun's menu has Sleep.

The window manager can do none of that itself. On Saule Linux a program
runs as root beside it for the purpose (saule-linux's `saule-system`): it
says how things stand in files in `/run/saule/system`, which are read here
a couple of times a second (`wm/System.sau`), and takes requests as files
dropped there. Anywhere else there is no such folder and the bar shows
none of it. For working on it, `SAULE_SYSTEM=folder` names a folder of
such files written by hand, and `SAULE_POWER_SUPPLY=folder` one standing
in for `/sys/class/power_supply`; `dev/` has both, ready:

```sh
SAULE_SYSTEM=dev/system SAULE_POWER_SUPPLY=dev/power saule run .
```

## Logging

The window manager logs through [saule-log](https://github.com/lauriszz123/saule-log),
one line per event on standard error, and passes on what the apps it started
write, so one terminal shows everything:

```
16:51:59.173 INFO  wm.session  window opened  floating=true id=1 size=300x340 title="About This System"
16:51:59.840 DEBUG settings  connected  service=saule.wm
```

`SAULE_LOG` chooses how much: `SAULE_LOG=debug`, or `SAULE_LOG=info,wm.session=debug`
for one part (`wm`, `wm.session`, `wm.launcher`, `wm.settings`, and the apps'
own names). `SAULE_LOG_FILE=/tmp/wm.log` keeps a copy. On Saule Linux, pass
them on the kernel command line: `make APPEND="saule.env.SAULE_LOG=debug" run-netbook`.

## Plan

See phases 4–6 in the Saule Linux
[ROADMAP](https://github.com/lauriszz123/saule-linux/blob/main/ROADMAP.md).

## Contributing

Bug reports, ideas and pull requests are welcome: see
[CONTRIBUTING.md](CONTRIBUTING.md). Every commit is signed off
(`git commit -s`).

## License

saule-wm is free software under the GNU General Public License, version 3
only ([LICENSE](LICENSE)), as all of Saule Linux is: it may be used,
changed and shared, and whatever is made from it and handed on is under
the same license, with its source. Copyright © 2026 lauriszz123 and the
contributors.
