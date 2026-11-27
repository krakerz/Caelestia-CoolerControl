# Caelestia-CoolerControl

Quickshell/QML widgets for Hyprland + Caelestia shell.

## Description

Caelestia-CoolerControl provides a suite of desktop widgets for the Hyprland window manager and Caelestia shell, built with Quickshell and QML. Widgets are Caelestia-style drawers that slide out from the screen frame and integrate with Caelestia's live colour scheme. Features include a calendar with multiple event sources, live system monitoring via CoolerControl, and a KDE-style window overview of the current workspace.

## Features

- Drawers that slide out from screen edges (top, bottom, left, right) or corners with positioning presets and x/y nudges
- Three drawer modes: hover (appears on frame edge hover), always (stays open), or pinned (user-controllable)
- Keybind-friendly IPC commands to toggle, open or close each panel
- Hover is ignored over fullscreen apps; a keybind opens a floating card instead
- Calendar widget with month grid and upcoming events list
- Multiple ICS calendar feeds (Google Calendar, Outlook / Microsoft 365, Nextcloud, etc.)
- Public holidays for multiple countries via Google Calendar or Nager API
- Thunderbird calendar integration with per-calendar colour customization
- CoolerControl system monitor: temperature, fan speed, power, frequency readings; show/hide, rename and reorder devices and readings in edit mode
- Timer panel with presets, manual adjust, finish notification and flashing alert
- Window overview (KDE "Present Windows" style): live thumbnails, workspace tabs (optionally special workspaces and other monitors), click or Enter to focus, type to filter
- Live Caelestia colour scheme integration with per-colour config overrides
- JSON configuration file with hot reload (no restart needed)
- Per-widget monitor targeting, layer control, and styling

## Dependencies

### Runtime

- **Hyprland** — Wayland compositor (monitor reserved areas, workspaces, fullscreen state, and overview window management)
- **Quickshell** (`qs` >= 0.3) — QML runtime providing `Quickshell`, `Quickshell.Hyprland`, `Quickshell.Wayland`, `Quickshell.Widgets`, and `Quickshell.Io`
- **Python 3** (`python3`, standard library only) — runs `scripts/events.py` to fetch and parse ICS feeds, public holidays, and Thunderbird calendars
- **Caelestia shell** *(optional)* — provides live `scheme.json` colours and reserved screen-edge frame dimensions (falls back to built-in default colours or `theme.source: "custom"` and `theme.frame` overrides when absent)
- **CoolerControl** (`coolercontrold` REST API, optional) — required for the CoolerControl hardware monitor widget (default `http://127.0.0.1:11987`)
- **notify-send** *(optional)* — sends desktop notifications when a timer finishes (`timer.notify`)
- **Thunderbird** *(optional)* — local profile calendar databases when `calendar.thunderbird.enabled` is `true`

### Build

None — pure QML and Python, no compilation required.

## Installation

```bash
git clone https://github.com/krakerz/Caelestia-CoolerControl ~/Caelestia-CoolerControl
cd ~/Caelestia-CoolerControl
./install.sh
```

`install.sh` creates a symlink at `~/.config/quickshell/caelestia-coolercontrol` and copies `config.example.json` to `~/.config/caelestia-coolercontrol/config.json` (with `0600` permissions) if no config exists yet.

## Building from source

No build step is needed; Quickshell loads the QML files and `scripts/events.py` directly from the cloned repository. Follow [Installation](#installation) from a clean clone.

## Usage

### Running

Edit `~/.config/caelestia-coolercontrol/config.json`, then start the widgets:

```bash
qs -c caelestia-coolercontrol
```

### Autostart

Add to `~/.config/caelestia/hypr-user.lua` inside the `hyprland.start` handler:

```lua
hl.exec_cmd("sleep 3 && qs -c caelestia-coolercontrol -n -d")
```

The `-n` flag disables focus, `-d` runs headless (no Caelestia terminal).

### Keybinds

Each panel can be toggled, opened, or closed via command-line IPC calls. Opened this way, a panel stays open until toggled or closed again:

```bash
qs -c caelestia-coolercontrol ipc call calendar toggle       # Toggle calendar visibility
qs -c caelestia-coolercontrol ipc call calendar open         # Open calendar
qs -c caelestia-coolercontrol ipc call calendar close        # Close calendar

qs -c caelestia-coolercontrol ipc call coolercontrol toggle  # Toggle CoolerControl visibility
qs -c caelestia-coolercontrol ipc call coolercontrol open    # Open CoolerControl
qs -c caelestia-coolercontrol ipc call coolercontrol close   # Close CoolerControl

qs -c caelestia-coolercontrol ipc call overview toggle       # Toggle window overview
qs -c caelestia-coolercontrol ipc call overview open         # Open window overview
qs -c caelestia-coolercontrol ipc call overview close        # Close window overview

qs -c caelestia-coolercontrol ipc call timer toggle          # Toggle timer visibility
qs -c caelestia-coolercontrol ipc call timer open            # Open timer
qs -c caelestia-coolercontrol ipc call timer close           # Close timer
qs -c caelestia-coolercontrol ipc call timer start 5         # Start timer with 5 minutes (0 = current duration)
qs -c caelestia-coolercontrol ipc call timer playPause       # Play or pause timer
qs -c caelestia-coolercontrol ipc call timer reset           # Reset timer
```

Example keybinds for `~/.config/caelestia/hypr-user.lua` (this is an example, not installed automatically):

```lua
hl.bind("SUPER + G", hl.dsp.exec_cmd("qs -c caelestia-coolercontrol ipc call calendar toggle"))
hl.bind("SUPER + H", hl.dsp.exec_cmd("qs -c caelestia-coolercontrol ipc call coolercontrol toggle"))
hl.bind("SUPER + W", hl.dsp.exec_cmd("qs -c caelestia-coolercontrol ipc call overview toggle"))
hl.bind("SUPER + J", hl.dsp.exec_cmd("qs -c caelestia-coolercontrol ipc call timer toggle"))
```

### Timer

`qs -c caelestia-coolercontrol ipc call timer toggle` opens or closes the timer panel from the bottom frame. The timer switches layouts based on state:

- **Idle**: Title + pin button, − time + buttons with play button, presets row.
- **Running**: Countdown only + pause button; progress bar underneath.
- **Paused**: Countdown + resume and cancel (×) buttons; progress bar underneath.
- **Finished**: "Done" text + dismiss button; panel flashes (if enabled) then auto-hides after a configurable delay.

Display & input:
- Large time display shows remaining duration (sized via `timeScale`). Click the time when idle or paused to type a new duration in `m`, `m:ss` or `h:mm:ss` format; press Enter to set it or Esc to cancel.
- Use the ±/+ buttons (visible in idle state) or scroll the mouse wheel (Shift+wheel for ±10 seconds, normal scroll for ±1 minute).
- Up to 3 quick-start presets (configurable, default 3, 5, 15 minutes; values ≥60 that are whole hours show as "h").

On finish: Optional desktop notification (`notify`, notify-send), optional command execution (`command`: shell string via `sh -c`, or argv array), panel flashes towards primary colour (if `flash` is true), shows "Done", then auto-hides after `hideAfter` seconds (default 10). Clicking the × dismisses it early. Panel stays open (doesn't auto-hide) from start until finished + hideAfter delay.

| Key | Default | Meaning |
|-----|---------|---------|
| timer.enabled | `true` | Enable the timer widget |
| timer.monitor | `"all"` | Monitor name, `"all"`, `"primary"`, or list of names |
| timer.position | `"bottom-left"` | Drawer position (`"top"`, `"bottom"`, `"left"`, `"right"`, `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`, `"left-top"`, `"left-bottom"`, `"right-top"`, `"right-bottom"`; see [Placement](#placement)) |
| timer.x | `0` | Horizontal pixel nudge from preset position (positive = right); ignored for left/right edges |
| timer.y | `0` | Vertical pixel nudge from preset position (positive = down); ignored for top/bottom edges |
| timer.mode | `"hover"` | Activation mode: `"hover"` (appears on frame edge hover), `"always"` (always visible) |
| timer.pinned | `false` | Persist the drawer open (user-toggleable via pin button) |
| timer.closeDelay | `300` | Milliseconds to wait before auto-closing after mouse leaves (idle only; the panel stays open while running, paused or finished) |
| timer.triggerSize | `10` | Hover strip depth from screen edge in pixels (default = frame thickness) |
| timer.layer | `"overlay"` | Wayland layer: `"overlay"` (above Caelestia, survives its restarts) or `"top"` |
| timer.hideOnFullscreen | `true` | Ignore hover and pinning while a fullscreen app is open; a keybind still opens the panel as a floating card |
| timer.width | `240` | Drawer width in pixels |
| timer.title | `"Timer"` | Widget title |
| timer.defaultMinutes | `5` | Default timer duration in minutes |
| timer.presets | `[3, 5, 15]` | Array of preset durations in minutes (up to 3; values ≥60 that are whole hours show as "h") |
| timer.hideAfter | `10` | Seconds to show "Done" after finish before auto-hiding |
| timer.flash | `true` | Flash the panel while showing "Done" (see the three flash settings below) |
| timer.flashColour | `"primary"` | Flash colour: `"#rrggbb"` or a Caelestia scheme colour name (`"primary"`, `"error"`, `"tertiary"`, ...) so it follows the scheme |
| timer.flashStrength | `0.45` | How strongly the panel tints while flashing, 0–1 |
| timer.flashSpeed | `900` | Duration of one full flash pulse in milliseconds |
| timer.notify | `true` | Send a desktop notification on finish (uses notify-send) |
| timer.command | `""` | Shell command to run on finish; string passed to `sh -c`, or array for argv-style (e.g. `"paplay /path/to/sound.oga"` or `["paplay", "/path/to/sound.oga"]`) |
| timer.timeScale | `2.2` | Time text size as a multiple of the base font size |

### Window overview

`qs -c caelestia-coolercontrol ipc call overview toggle` shows the windows on the focused monitor's current workspace (or its open special workspace) as live thumbnails, KDE "Present Windows" style. A tab bar at the top previews the other workspaces; windows on hidden workspaces get live thumbnails too.

- Click or Enter focuses a window and closes the overview, switching to its workspace first if needed; middle-click closes a window.
- Arrow keys / Tab move the selection, typing filters by title or app, Backspace edits the filter.
- Tabs: click one to preview it, double-click (or Enter on an empty one) to go there; Ctrl+Tab / Ctrl+Shift+Tab, PgDn / PgUp, Ctrl+←/→ or the mouse wheel over the tab bar cycle them. The dot marks the workspace that's on screen.
- Esc clears the filter, then closes; clicking the backdrop closes too.

| Key | Default | Meaning |
|-----|---------|---------|
| overview.enabled | `true` | Enable the overview |
| overview.showTabs | `true` | Show the workspace tab bar (hidden anyway when there's only one tab) |
| overview.allMonitors | `false` | Also list workspaces on other monitors (their tabs show the monitor name) |
| overview.showSpecial | `false` | Also list special workspaces (an open special workspace is always listed) |
| overview.showEmpty | `false` | Also list workspaces without windows (e.g. persistent ones) |
| overview.tabIcons | `4` | App icons per tab; extra windows show as "+N" (`0` = none) |
| overview.live | `true` | Live thumbnails (false = a still frame per window) |
| overview.dim | `0.7` | Backdrop opacity |
| overview.margin | `80` | Screen margin around the thumbnails |
| overview.gap | `28` | Gap between thumbnails |
| overview.maxThumbHeight | `0.55` | Max thumbnail height as a fraction of the screen |
| overview.showHint | `true` | Show the key hint line at the top |

### Configuration

All settings live in `~/.config/caelestia-coolercontrol/config.json` (or `$CAELESTIA_COOLERCONTROL_CONFIG` if set). Changes are applied instantly without restarting.

#### Placement

Panels are positioned on the screen frame edge, with presets for edges and corners. Use `position` to select the preset, then `x` and `y` to nudge from there:

- **Edge positions** (attached to the middle of the edge):
  - `"top"`, `"bottom"`: use `x` to shift left/right, `y` is ignored
  - `"left"`, `"right"`: use `y` to shift up/down, `x` is ignored
- **Corner positions** (attached to the top or bottom edge, flush against the side):
  - `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`: use `x` to shift away from corner along the edge, `y` is ignored
- **Side positions anchored to one end** (attached to the left/right edge):
  - `"left-top"`, `"right-top"`: `y` is the distance from the top, the panel grows downward
  - `"left-bottom"`, `"right-bottom"`: negative `y` lifts it from the bottom, the panel grows upward

Nudges are in screen directions (positive = right / down). With a centred preset (`"left"`, `"right"`, `"top"`, `"bottom"`) the nudge is relative to the centre, so the panel's ends move when its content grows; use an anchored preset to keep one end fixed.

Example: calendar on the right edge, its top 70 px below the frame:
```json
{
  "position": "right-top",
  "y": 70
}
```

Example: calendar centred on the top edge, nudged 200 pixels right:
```json
{
  "position": "top",
  "x": 200
}
```

| Section | Key | Default | Meaning |
|---------|-----|---------|---------|
| **theme** | source | `"caelestia"` | Colour scheme source: `"caelestia"` (live), or `"custom"` for config-only |
| | schemePath | (XDG_STATE_HOME)/caelestia/scheme.json | Path to Caelestia's scheme.json (with fallback to ~/.local/state/caelestia/scheme.json) |
| | colours | `{}` | Per-colour overrides as `{name: "#RRGGBB" or "RRGGBB"}` |
| | font | `"Rubik"` | UI font name |
| | monoFont | `"JetBrains Mono NF"` | Monospace font for values |
| | fontSize | `13` | Base font size in pixels |
| | panelRounding | `25` | Corner radius for drawer panels |
| | cardRounding | `17` | Corner radius for cards inside panels |
| | padding | `15` | Internal padding of drawers (`16` in `config.example.json`) |
| | cardPadding | `14` | Internal padding of cards |
| | spacing | `12` | Spacing between items in drawers |
| | animDuration | `400` | Animation duration in milliseconds for drawer open/close |
| | frame.barWidth | `"auto"` | Width of Caelestia's bar (read from the reserved screen edge when `"auto"`, or a number to override) |
| | frame.thickness | `"auto"` | Thickness of Caelestia's screen edge (read from the reserved screen edge when `"auto"`, or a number to override) |
| **calendar** | enabled | `true` | Enable the calendar widget |
| | monitor | `"all"` | Monitor name, `"all"`, `"primary"`, or list of names |
| | position | `"top-left"` | Drawer position (see [Placement](#placement)) |
| | x | `0` | Horizontal pixel nudge from preset position (positive = right); ignored for left/right edges |
| | y | `0` | Vertical pixel nudge from preset position (positive = down); ignored for top/bottom edges |
| | mode | `"hover"` | Activation mode: `"hover"` (appears on frame edge hover), `"always"` (always visible) |
| | pinned | `false` | Persist the drawer open (user-toggleable via pin button) |
| | closeDelay | `300` | Milliseconds to wait before auto-closing after mouse leaves |
| | triggerSize | `10` | Hover strip depth from screen edge in pixels (default = frame thickness) |
| | triggerArea | `"grid"` | Calendar on a left/right edge: hover strip only alongside the month grid (`"grid"`) or the whole panel (`"panel"`), keeping the rest of the edge free for Caelestia |
| | layer | `"overlay"` | Wayland layer: `"overlay"` (above Caelestia, survives its restarts) or `"top"` |
| | hideOnFullscreen | `true` | Ignore hover and pinning while a fullscreen app is open; a keybind still opens the panel as a floating card |
| | fullscreenMargin | `10` | Gap between the floating card and the screen edge over fullscreen apps |
| | width | `360` | Drawer width in pixels |
| | locale | `""` | Locale for date/time display (e.g. `"en_US"`, empty = system default) |
| | firstDayOfWeek | `1` | First weekday: 0 = Sunday, 1 = Monday |
| | weekendDays | `[0, 6]` | Weekend days (0 = Sunday, 6 = Saturday) |
| | timeFormat | `"24h"` | Time display: `"24h"` or `"12h"` |
| | dateFormat | `"ddd d MMM"` | Date format of the day headers in the upcoming list ([Qt date format](https://doc.qt.io/qt-6/qdate.html#toString)) |
| | cellHeight | 80% of cell width | Height of a day cell in the month grid, in pixels |
| | showEventList | `true` | Show upcoming events list below calendar |
| | showEventDetails | `true` | Show time and source for each event |
| | showErrors | `true` | Display fetch/parse errors in the widget |
| | upcomingDays | `14` | Lookahead range for upcoming events |
| | maxUpcoming | `8` | Maximum events to show in the list |
| | refreshMinutes | `30` | How often to re-fetch calendar data |
| | monthsBack | `2` | Months of history to load |
| | monthsAhead | `12` | Months of future data to load |
| | ics | `[{name: "Google", url: "", color: "", enabled: true}]` | Array of ICS feeds; `url` accepts webcal:// and https://, `color` is optional hex, `enabled` controls inclusion |
| | holidays.provider | `"google"` | Holiday data source: `"google"` or `"nager"` |
| | holidays.countries | `["ID"]` | ISO country codes (e.g. `["US", "GB", "DE"]`); custom codes used verbatim as Google Calendar slugs |
| | holidays.language | `"en"` | Language for holiday names (e.g. `"en"`, `"de"`, `"fr"`) |
| | holidays.includeObservances | `false` | Include observance days (e.g. observed holidays not on the official date) |
| | holidays.localNames | `false` | `"nager"` provider only: show holiday names in the country's own language |
| | holidays.color | `""` | Colour for holiday events (optional hex) |
| | holidays.refreshHours | `168` | Cache TTL for holiday data |
| | thunderbird.enabled | `true` | Import Thunderbird calendars |
| | thunderbird.profile | `"auto"` | Profile path or `"auto"` to auto-detect |
| | thunderbird.calendars | `"all"` | Calendar names to include (a list, or one name) or `"all"` |
| | thunderbird.colors | `{}` | Per-calendar colour overrides as `{name: "#RRGGBB"}` |
| **coolercontrol** | enabled | `true` | Enable the CoolerControl widget |
| | monitor | `"all"` | Monitor name, `"all"`, `"primary"`, or list of names |
| | position | `"top-right"` | Drawer position (see [Placement](#placement)) |
| | x | `0` | Horizontal pixel nudge from preset position (positive = right); ignored for left/right edges |
| | y | `0` | Vertical pixel nudge from preset position (positive = down); ignored for top/bottom edges |
| | mode | `"hover"` | Activation mode: `"hover"` or `"always"` |
| | pinned | `false` | Persist the drawer open (user-toggleable) |
| | closeDelay | `300` | Milliseconds to wait before auto-closing after mouse leaves |
| | triggerSize | `10` | Hover strip depth from screen edge in pixels (default = frame thickness) |
| | layer | `"overlay"` | Wayland layer: `"overlay"` (above Caelestia, survives its restarts) or `"top"` |
| | hideOnFullscreen | `true` | Ignore hover and pinning while a fullscreen app is open; a keybind still opens the panel as a floating card |
| | fullscreenMargin | `10` | Gap between the floating card and the screen edge over fullscreen apps |
| | width | `340` | Drawer width |
| | title | `"CoolerControl"` | Widget title |
| | url | `"http://127.0.0.1:11987"` | CoolerControl REST API base URL |
| | token | `""` | API bearer token (see FAQ) |
| | pollSeconds | `2` | Update interval |
| | columns | `1` | Layout columns for readings |
| | showDeviceNames | `true` | Show device name headers |
| | showBars | `true` | Show progress bars for readings |
| | showEditButton | `true` | Show gear icon to toggle edit mode |
| | tempUnit | `"C"` | Temperature unit: `"C"` or `"F"` |
| | tempDecimals | `1` | Decimal places for temperatures |
| | warnTemp | `75` | Warning threshold for temperatures (°C) |
| | critTemp | `90` | Critical threshold for temperatures (°C) |
| | thresholds | `{}` | Per-reading overrides as `{"Device/Label": {warn: 70, crit: 85}}` |
| | barMax | `{}` | Per-reading bar ceiling as `{"Device/Label": 100}` |
| | labels | `{}` | Per-reading display name overrides as `{"Device/Label": "Custom Name"}` |
| | deviceOrder | `[]` | Device card order (device names); set by the arrows in edit mode. Unlisted devices follow in a fixed default order: CPU, GPU, AIO/PSU, other sensors |
| | readingOrder | `{}` | Reading order per device: `{"<Device>": ["<Device>/<Label>", ...]}`; set by the arrows in edit mode |
| | newReadingsVisible | `true` | New readings visible by default; set to `false` for whitelist mode |
| | hidden | `[]` | Hidden readings in default mode as `["Device/Label", ...]` |
| | shown | `[]` | Shown readings in whitelist mode as `["Device/Label", ...]` |
| | maxHeight | `900` | Maximum height of the readings list in pixels (scrolls if exceeded) |

## FAQ

### How do I get a Google Calendar secret iCal address?

1. Open Google Calendar and go to Settings.
2. Find the calendar in the left sidebar, click the three dots, and select "Settings and sharing".
3. Scroll to "Integrate calendar" and copy the "Secret address in iCalendar format" (the https:// link ending in .ics).
4. Paste it into `calendar.ics[].url` in config.json.

Outlook / Microsoft 365 works the same way: Settings → Calendar → Shared calendars → Publish a calendar, then copy the ICS link (`webcal://` links are fine). Each feed is an object; a bare URL string also works:

```json
"ics": [
  { "name": "Outlook", "url": "webcal://outlook.office365.com/owa/calendar/.../reachcalendar.ics", "color": "" },
  "https://calendar.google.com/calendar/ical/.../basic.ics"
]
```

### How do I create a CoolerControl access token?

1. Open the CoolerControl daemon UI (default http://127.0.0.1:11987).
2. Go to Settings → Access Tokens.
3. Create a new token (or use an existing one).
4. Paste the token into `coolercontrol.token` in config.json.

### How do I hide or show CoolerControl readings?

Click the gear icon in the widget header to enter edit mode. Tick boxes show or hide a whole device or individual readings, and the up/down arrows move a device card or a reading within its card. The panel title, device names, and reading names become editable text fields — type to rename, press Enter or click away to save, or press Esc to cancel. Empty names restore their defaults. Changes are written to `coolercontrol.hidden`, `coolercontrol.shown`, `coolercontrol.title`, `coolercontrol.labels`, `coolercontrol.deviceOrder` and `coolercontrol.readingOrder` in config.json. The panel stays open while editing.

### What is the reading key format?

Each reading has a unique key in the form `"<Device name>/<Label>"`, e.g. `"GPU 0/Memory"` or `"CPU/Package"`. Use this key format in `thresholds`, `barMax`, `hidden`, and `shown`. For custom names in `coolercontrol.labels`, device names are stored under keys like `"@GPU 0"`, while reading labels use the full key `"GPU 0/Memory"`.

### Can I use a different holidays provider?

Yes. Set `calendar.holidays.provider` to:
- `"google"` (default): Fetches from Google Calendar public holiday calendars. Country codes map to Google slugs (e.g. `"US"` → `"usa"`, `"DE"` → `"german"`). Custom codes are used verbatim as slugs.
- `"nager"`: Fetches from the Nager.Date API. Country codes must be ISO 3166-1 alpha-2 (e.g. `"US"`, `"DE"`).

### Does config reload without restarting?

Yes. Any change to `~/.config/caelestia-coolercontrol/config.json` is applied instantly. Calendar feeds and CoolerControl settings re-sync, and the UI updates live.

## License

MIT License — see [LICENSE](LICENSE).

Uses [Lucide icons](https://lucide.dev) (ISC licensed, see [icons/LICENSE-lucide.txt](icons/LICENSE-lucide.txt)).

---

### Notes

Built and maintained with the help of AI.
