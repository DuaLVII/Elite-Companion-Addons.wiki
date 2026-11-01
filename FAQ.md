## For players

**Why doesn't the app come with any addons?**
So you only have what you use. Every module that isn't part of the core dashboard is an addon in the gallery, each a
folder on its own, so it installs, updates and is removed without touching anything else.

**Are addons safe?**
Gallery addons are checked automatically and reviewed before they're listed. Every addon, gallery or not, runs in the
app's sandbox: scripts can't read or write your files or reach the internet, except EDSM and Spansh through the app
when the addon declares it; and `module.xml` is checked against the [safety rules](Safety-Rules) every time it
loads. Addons installed from a link haven't been reviewed, so only use ones from people you trust.

**Do addons work without the game running?**
Yes. At start-up the app reads back today's journal, so modules fill in from today's play. Some (the fleet carrier and
Powerplay sets, for example) read the last few weeks too.

**I removed an addon and my dashboard shows "folder is missing".**
Close those modules, or install the addon again from the gallery.

**Does updating an addon lose its data?**
No. What a module has saved (totals, history, settings) is kept through updates.

**Can I have the same addon twice with different settings?**
Yes: add another copy from **MODULES → + Add**. Each copy keeps its own settings and saved data.

## For authors

**Do I need to know how to code?**
No. The [designer](Making-Addons-Without-Code) builds the layout and writes the script from rules, and can test it
against your journal before you save.

**Which language are scripts in?**
Modern JavaScript (`let`, arrow functions, template strings, classes…), run by the app. There's no `fetch`, `require`
or file access; see the [Script API](Script-API) for what's there.

**Why is the view called `module.xml` and not `.xaml`?**
Visual Studio tries to compile every `.xaml` file into the app it's building, which breaks the build for anyone
working on the app itself. It's plain WPF XAML inside.

**Can my addon use another addon's data, or shared helper files?**
No: a gallery addon is one self-contained folder, so it can't depend on anything else being installed. If two of your
addons need the same data (say, a materials table), put a copy in each.

**My numbers double after restarting the app.**
The same events arrive again in the start-up replay. See [each event once](Journal-Events#each-event-once).

**How do I make it look right in every theme?**
Use the theme's colours (`{StaticResource Hud}`, `HudText`, `HudDim`, `Good`, `Warn`, `Danger`…), never fixed colours
like `"#FF9830"`. Try a light theme before you publish.

**Can my addon play sounds?**
Not from a script. Sounds belong to sound packs, which the player chooses (STUDIO → Sounds editor). Use `notify(…)`:
notifications already play the pack's notification sound.

**What happens when I publish an update?**
Raise `version` in `addon.json` and send a pull request. Once it's merged, everyone who has it sees **Update** in the
gallery. See [Publishing to the gallery](Publishing-to-the-Gallery#updating).

**Something in this wiki is wrong or missing.**
Open an issue on the [gallery repo](https://github.com/DuaLVII/Elite-Companion-Addons/issues), or a pull request to
its `docs/` folder.
