Welcome to the **Elite Companion addons** wiki: how to find and use addons, and how to make your own, from a first
"hello" to publishing in the gallery.

An **addon** is a module for the Elite Companion dashboard: a folder with up to three files, **addon.json** (its name
and details), **module.xml** (what it looks like) and **script.js** (what it does). The app loads it like any other
module: add copies of it, move it, resize it, pop it out and put it on any tab. Every addon lives in the
**[addon gallery](https://github.com/DuaLVII/Elite-Companion-Addons)**, and none come built into the app, so you only
install what you want.

## Using addons

- **[Using addons](Using-Addons)**: the gallery, installing, updating, removing, settings and languages.
- **[Addon catalogue](Addon-Catalogue)**: every addon in the gallery, by category.

## Making addons

1. **[Your first addon](Your-First-Addon)**: a working module in about ten minutes.
2. **[Making addons without code](Making-Addons-Without-Code)**: the designer, rules and the test bench.
3. **[addon.json](Addon-json)**: name, category, version, settings.
4. **[module.xml](Module-xml)**: layout, bindings, styles, theme colours, lists, buttons.
5. **[Script API](Script-API)**: every function a script can use.

## Reference

| Page | What's in it |
|---|---|
| [Journal events](Journal-Events) | how events reach your script, replays, history, the events you'll use most, Status.json and side files |
| [Game state](Game-State) | everything `Game.…` / `game.…` can tell you without a script, and the lists the app keeps |
| [Charts and sizes](Charts-and-Sizes) | the app's graphs and gauges, and fitting narrow and wide modules |
| [Languages](Languages) | translating your addon |
| [Going online](Going-Online) | fetching from EDSM and Spansh |
| [Recipes](Recipes) | copy-paste patterns: per-day totals, countdowns, each event once… |
| [Safety rules](Safety-Rules) | what module.xml can and can't contain, and why |

## Sharing

- **[Publishing to the gallery](Publishing-to-the-Gallery)**: from your Addons folder to everyone's app, and updating.
- **[Troubleshooting](Troubleshooting)** and **[FAQ](FAQ)**.

## Good to know

- **Live reload:** save any file while the app is running and every copy of the module reloads at once. Mistakes show
  in orange inside the module (script errors with the line number) instead of crashing anything.
- **Learn from the gallery:** every addon there is a plain folder you can read and copy from. Good ones to start with
  are listed under [Examples to learn from](Addon-Catalogue#examples-to-learn-from).
- **The journal itself** is documented at [elite-journal.readthedocs.io](https://elite-journal.readthedocs.io/): every
  event and field the game writes.
