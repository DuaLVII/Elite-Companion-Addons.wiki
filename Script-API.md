Modern JavaScript (`let`, arrow functions, template strings, spread, classes…). It runs inside the app with **no access
to files or the internet** (except asking the app to fetch from [EDSM or Spansh](Going-Online)), and any single call
that runs longer than 2 seconds is stopped. Each copy of a module runs its own script.

## At a glance

| Function | What it does |
|---|---|
| [`on(name, fn)`](#on) | run `fn` for journal events, Status updates, side files, ticks, clicks, changes… |
| [`set(name, value)` / `get(name)`](#set-and-get) | values the view shows as `{Binding V[name]}` |
| [`store`](#store) | values saved between sessions, per module copy (`store.shared`: for every copy) |
| [`metric(name, n, label, unit)`](#metric) | a point on a graph |
| [`notify(text, level, seconds)`](#notify) | a notification on the top bar |
| `log(text)` | a line in the Ship's Log module |
| `console.log(…)` | shows in the status line at the bottom of the window (for testing) |
| `fmt(n, decimals)` | `1234567` → `1,234,567` |
| `short(n, "cr")` | `1234567` → `1.2M cr` |
| [`game.…`](Game-State) | read anything the app knows: `game.StarSystem`, `game.Credits`… |
| [`wantHistory()`](Journal-Events#history) | also receive the last ~5 weeks of key events at startup |
| [`setting(key, fallback)`](#settings) | a value the player set in the module's ⚙ menu (listed in addon.json `"settings"`) |
| [`tally(name, label, amount)`](#tally) | adds to a bar of a `BarList` or a slice of a `DonutChart` |
| `copy(text)` | puts text on the clipboard (a system name to paste in the galaxy map…) |
| `include("_shared/file.js")` | your own addons only: runs a file from `Addons\_shared` first (not allowed in the gallery) |
| [`web.edsm(…)` / `web.spansh(…)`](Going-Online) | ask the app to fetch from EDSM / Spansh |
| [`web.spanshSearch(kind, body, cb)`](Going-Online#spansh-searches) | Spansh's system / station / body search |
| [`size()`](Charts-and-Sizes#in-the-script) | `"tiny"`, `"compact"`, `"normal"` or `"wide"` |
| [`tr(key, english, …)` / `lang()`](Languages) | a translated text / the current language |

Don't name your own variables after any of these (`on`, `set`, `get`, `store`, `metric`, `notify`, `log`, `console`,
`fmt`, `short`, `game`, `wantHistory`, `include`, `web`, `size`, `tr`, `lang`, `setting`, `tally`, `copy`).

## on

```js
on("FSDJump", (e, replay) => { … });   // a journal event: e is exactly what the game wrote
on("*", (e, replay) => { … });          // every journal event
on("Status", s => { … });               // each Status.json update (flags, fuel, pips, lat/long…)
on("tick", () => { … });                // once a second
on("Market", m => { … });               // side files: Backpack, ShipLocker, ModulesInfo, Market, Outfitting, Shipyard, FCMaterials
on("click:reset", value => { … });      // a button with Tag="reset" was clicked (value = its CommandParameter)
on("change:search", value => { … });    // the view changed V[search] (a two-way bound box, check box, slider)
on("change", (name, value) => { … });   // any of those
on("resize", size => { … });            // the module's width class changed
on("language", () => { … });            // the player changed language
```

`replay` is `true` while the app reads back earlier events at startup (or when the module is added part-way through a
session): fill in your numbers, but don't pop notifications for old events. See [Journal events](Journal-Events).

The game also writes some side-file names as journal events (sometimes without the lists), so check arrays exist:
`if (Array.isArray(m.Items)) …`.

## set and get

```js
set("jumps", 12);                       // {Binding V[jumps]}
set("rows", [{ name: "Gold", tons: 3 }]);
set("lowFuel", true);                   // for a DataTrigger
let search = get("search");             // read back a value (e.g. one the view changed)
```

Values that haven't really changed aren't sent to the view again, so it's fine to call `show()` often. The app
gathers up `set()` calls and shows the newest value of each a moment later (so ten `set("rows", …)` in a row cost
one redraw), and `get()` always gives back the newest value. A module that can't be seen (on another tab or page)
isn't redrawn at all until it's back on screen.

## store

Saved between sessions in `addondata.json` next to the app's settings.

```js
let st = store.get("state", { total: 0, days: {} });   // the fallback is used the first time
st.total++;
store.set("state", st);

store.shared.set("presets", list);   // shared by every copy of this addon
store.shared.get("presets", []);
```

- `store` is per module copy, so two copies can track different things.
- Save whole objects; keep them small (trim old entries, e.g. keep 60 days).
- Bump the key (`"state2"`) if you change the shape of what you store.

## metric

```js
metric("myaddon.earned", total, "Earned this session", "cr");
```

Adds a point to a graph series called `addon.myaddon.earned`, shown with
`<controls:TimeSeriesChart Series="addon.myaddon.earned"/>`. Prefix the name with your addon's id so it doesn't clash.

## notify

```js
notify("★ BIG BOUNTY · 1,200,000 CR", "warning", 8);   // "info", "warning" or "danger"; seconds on screen
```

Players can switch addon messages off under ALERTS → "Messages from addons". Don't notify during `replay`.

## settings

Things the player can change per module copy, from a ⚙ button on the module's title bar. List them in addon.json:

```json
"settings": [
  { "key": "minBounty", "label": "Alert for bounties over", "type": "number", "default": 1000000 },
  { "key": "sound", "label": "Play the alert", "type": "yesno", "default": true },
  { "key": "nick", "label": "Call me", "type": "text", "default": "Commander", "hint": "Shown in the greeting" }
]
```

`type` is `number`, `yesno` or `text`. Read them with `setting(key, fallback)`, and hear changes as they happen:

```js
let minBounty = setting("minBounty", 1000000);
on("setting", (key, value) => { if (key === "minBounty") { minBounty = value; show(); } });
```

## tally

```js
tally("myaddon.kills", e.Target_Localised || e.Target, 1);   // one more for this bar / slice
```

Shown with `<controls:BarList Key="addon.myaddon.kills"/>` or `<controls:DonutChart Key="addon.myaddon.kills"/>`.
Kept until the app closes; use `store` for anything that should last.

## A typical script

```js
wantHistory();                                     // if you need older events too

let st = store.get("state1", { count: 0 });
const save = () => store.set("state1", st);

on("Bounty", (e, replay) => {
    st.count++;
    save();
    if (!replay && e.TotalReward >= 1000000) notify("Big one!", "info", 5);
    show();
});

function show() {                                  // one place that sends everything to the view
    set("count", fmt(st.count));
}

show();
```

Having a single `show()` keeps things simple, and the app calls it for you when the language changes.

## Keeping it quick

Scripts run on the app's main thread, so a slow one holds the window up. The console's `perf` command lists the time
each addon takes.

- **Only listen for what you use.** An event nobody listens for isn't even read into your script; `on("*", …)` makes
  every event go through it.
- **Not much in `tick`.** It runs every second whether anything happened or not: check a value, don't rebuild lists.
- **Big tables once.** Put data tables in `const`s at the end of the file (they're read when the script starts) and
  build any lookup from them the first time it's needed, not on every event.
- **During `replay`,** add things up but skip work only the screen needs (sorting long lists, formatting), or do it in
  one `show()`: the app already waits until the replay's queued events are done before redrawing.
- **Keep `store` small.** It's saved as text: trim old entries (keep 60 days, the last 200 items…).
