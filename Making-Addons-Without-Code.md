You don't need to write XAML or JavaScript to make an addon: the **designer** builds the layout and writes the script
from "when this happens, do that" rules. Open it with **MODULES → ✎ Designer**, **Make your own** in the gallery, or
**STUDIO** on the title bar.

## Building the layout

- **✨ Quick start** asks "What do you want to make?" (track something, show game info, alert me when…, a timer,
  an example, or blank) and a couple of questions, then makes a whole working module, layout and rules, to carry on
  from. It opens by itself the first time.
- **Simple / Advanced** (top right): Simple, the default, keeps to the main tabs, pieces, steps and settings;
  Advanced adds decorations, online look-ups, charts, your own code, publishing and every setting.
- **⚠ To check** (top right) lists what's missing or unfinished (a value shown that nothing sets, a button that does
  nothing, a list that never gets rows, a rule with no steps…), each with a **Fix it** button.

- Drag pieces onto the module (labels, big numbers, progress bars, gauges, line graphs, lists, tables, countdowns, a
  surface compass, buttons, check boxes, text boxes, columns, rows and fold-away sections), or click a piece to add it
  after the selected one.
- Click a piece to change it on the right. **Shows** picks a value from the game (`Game.…`, with friendly names and
  the live value) or a value your script sets (`V[…]`). Colours are theme colours only, so it suits every theme.
- A **List** can show a list your script sets, or one of **the app's lists**, which fill themselves: systems visited
  recently, stations docked at recently, the plotted route, cargo, missions, bodies in this system, refined this
  session, the last prospected asteroid, ranks and the ship's log (**List from → ▾ Pick**).
- **Table**: like a list, but each field is a column with a width you choose (pixels, or blank to share out the rest),
  titles above and stripes on every other row.
- **Countdown / timer** counts down to a moment (or, set to *up*, counts up from it): a rule sets the value to
  *90 seconds from now* (type the number in a SET step and pick it), or the script sets `Date.now() + ms`. It turns
  yellow and red near the end and shows your text (`NOW`) at zero.
- **Surface compass** points to a latitude / longitude on the planet you're at, relative to where you're heading, with
  the bearing and distance. The target can be numbers or your values (set from an event or text boxes).
- **Fold-away section** is a group with a title that opens and closes; pieces go inside it like a group.
- The **Reference** tab lists everything an addon can use (the app's lists and their fields, game values with their
  live value, journal events and their fields, script functions, module.xml bindings), searchable, with copy buttons.
- **In narrow modules** and **Only show when** set the responsive and conditional bits for you; the width buttons
  and the small previews show it at every size.
- **Save to Addons** writes `design.json` (the designer's file), `module.xml` (generated from it) and `addon.json`
  into `Addons\<Name>\`, plus a starter `script.js` listing the values to set, only if there isn't one already. The
  designer never changes `script.js` once it exists. `module.xml` is rewritten on every save, so make layout
  changes in the designer rather than by hand.
- **Open ▾** opens anything made in the designer (folders with a `design.json`), including ones installed from the
  gallery. Addons written by hand can't be opened in it.

## Decorations

**Decorate** draws shapes for the module's background (or the whole module, if it's decorative):

- Shapes: circle, rectangle, ring, line, star, polygon, arc, a path you draw with the mouse, text and a starfield.
  Drag them in, then move, resize (◢) and turn (○) them on the canvas; layers set what's in front.
- Each shape has theme colours (with an optional fade to a second colour), an outline, opacity, a **repeat** (mirror,
  or radial × N round the middle: move a shape out from the middle to make petals) and a **motion** (spin, pulse, bob,
  sway, flicker, glow, orbit, drift) with its own time, amount and a stagger between copies.
- **3D** copies every shape behind itself at a depth, joins them at the corners (or everywhere, or not at all) and
  turns it in perspective, like the logo: wireframe or solid, tilted, turning, rocking or tumbling, and it can jiggle
  on jumps and supercruise like the logo too. Shapes can be kept flat behind the 3D ones.
- It's written into module.xml as the app's `<controls:DecoCanvas Height="…" Design="…"/>`: no code, nothing to load,
  and it only redraws while something moves. It fills the module behind the layout's pieces and scales to fit.
- Rules can make the drawing react: **PLAY** an effect (pop, spin round, flash, shake, wobble, blink) on one shape or
  everything, and **COLOUR** a shape in another theme colour (or back to its own), e.g. the core turns red on low fuel.

## Rules

**Rules** ("when this happens, do that") write the script for you:

- **When**: a journal event happens (pick from a list with plain names, or type any event), every second, the module
  starts, a button is clicked, a check box / text box changes, the ship's status changes (landing gear, hardpoints,
  cargo scoop, on foot… turning on, off or either), a timer goes off (every N minutes), nothing happens (no journal
  events for N seconds; once per quiet spell), or a value crosses a level (`Fuel (%)` drops below `25`; checked every
  second, runs once each time it goes past). *Only new events* skips today's earlier events that the app reads back
  at start.
- **Steps**: add / take away, set, keep the highest, reset, add to a list (newest first, keep the last N; one value per
  field of the layout's list), empty a list, graph (a point on a line the layout's graph shows), notify, ship's log,
  and **if … otherwise …** (with *only when it becomes true*, for alerts checked every second).
- Values can be a number, text with `{jumps}` / `{e.StarSystem}` / `{game.FuelPercent}` in it, a field of the event,
  one of your values, a game value or the time.
- **Settings for users:** tick *people can change it* on a value in RULES → VALUES (and give it a name to show). Whoever
  installs the addon then gets a ⚙ button on the module to change it (a number, text or a check box); its start value is
  the default, and each copy of the module keeps its own.
- **Clickable list rows:** tick *Rows can be clicked* on a List or Table and give it a click name. A rule *WHEN a button
  is clicked* with that name runs with the clicked row's fields as the event's (`{e.system}`), e.g. **COPY** it to the
  clipboard.
- **IF … AND / OR …:** an IF can have up to four conditions, all needed (AND) or any one (OR).
- **TRANSLATE** (Advanced): the module's texts in other languages, saved as its own `lang\*.json`; the module follows
  the app's language or the one picked in its 🌐 menu.
- **Export for the gallery…** makes a folder of just the files to upload (or *As a zip…* to send to someone).
- **Check boxes and text boxes remember** what they're set to between restarts (each copy of the module its own);
  untick *Remember it when the app restarts* on the piece to have it start fresh each time.
- **Values** panel: start values, **remember** (kept across restarts, without counting old events twice) and
  **new session resets** (back to the start on LoadGame). **Templates** has ready-made rules to start from.
- **ASK ONLINE** asks EDSM or Spansh for you: system information, traffic, deaths, bodies, stations, minor factions,
  systems nearby, the game server's status, or the nearest systems in a state (war, election, boom…, from Spansh), or
  your own call (any allowed path, with settings, keeping parts of the answer like `traffic.day`). Each part of the
  answer goes into one of your values or lists (lists are ready for a List piece), the reason goes into another if it
  fails, and **THEN** steps run once it answers. Saving adds the sites to `"web"` in addon.json.
- **Your own code** is added to the end of the script; the values are in `V` (`V.jumps`), call `changed()` after
  changing them.

With rules (or own code), saving writes `script.js` from them every time, starting with `// @designer-rules`. If the
folder has a `script.js` written by hand, the designer asks first and keeps the old one as `script.old.js`. Without
rules, `script.js` is left to you.

## Testing and publishing

- **▶ TEST** runs the design for real without saving it. On the left, send any journal event (the ones your rules
  listen for are one click away, with believable values you can change), or feed it today's journal: **All at once**
  (as when the app starts) or **Play back**, one event every half second. The module in the middle reacts, its
  buttons and check boxes work, and the log on the right shows each event, every rule that ran, each value that
  changed (`profit: 0 → 1250000`), notifications and Ship's Log lines (in the log, not the real top bar), and script
  errors. **Start again** rebuilds it with every value back at its start.
- **Formulas:** wherever a rule step takes a value, start with `=` for maths: `= {earned} - {spent}`,
  `= round({tonnes} / {hours}, 1)`, `= max({best}, {e.TotalSale})`. Numbers, `+ - * / %`, brackets, `{value}`,
  `{e.Field}`, `{game.X}`, and `round min max abs floor ceil sqrt pow`. They're checked as you type, and a sum that
  goes wrong at run time (dividing by nothing) gives 0 instead of stopping the rule.
- **Sums inside text:** put them in `{= … }`, e.g. a NOTIFY of `Profit: {= {earned} - {spent}} cr` or
  `{= round({distance} / {jumps}, 1)} ly a jump`.
- **PUBLISH** gets it ready for the gallery (then see [Publishing to the gallery](Publishing-to-the-Gallery)): the gallery's own checks (so the pull request passes), a **preview
  picture** made from the module, the version with **+0.0.1 / +0.1 / +1** and **What's new** lines (saved in
  `addon.json` as `changes`), and **Export for the gallery…**, a zip of the addon's folder to upload.

## When to write it by hand instead

The designer covers most modules. Write `module.xml` and `script.js` yourself (see [module.xml](Module-xml) and the
[Script API](Script-API)) when you need layouts it doesn't offer, big data tables, or logic that's easier as code.
You can also start in the designer and switch: once you edit `module.xml` by hand, stop saving from the designer (it
rewrites `module.xml` on every save), and a hand-written `script.js` is never overwritten without asking.
