Everything in Elite Companion beyond the core dashboard is an addon, installed from the **gallery**. This page is
for players: finding, installing, updating and setting up addons. (To make your own, start at
[Your first addon](Your-First-Addon).)

## The gallery

Open it with **GALLERY** on the title bar, or **MODULES → ⬇ Gallery**. The first time, it loads the list from
GitHub (a loading card shows while it does); after that it opens straight away and checks for anything new every so
often.

- **BROWSE**: addons, plus themes, layouts, languages and sound packs, each with a count.
- **YOURS**:
  - **★ New for you**: addons added since you last looked (the GALLERY button shows a badge when there are some).
  - **✓ Installed**, **⬆ Updates** (with an **Update all** button when there are several) and **♥ Favourites**.
  - **⇩ From links**: addons you installed from a GitHub link rather than the gallery (see below).
- **CATEGORIES**: Commander & Ship, Engineering, Exploration, Combat, Fleet Carrier, Powerplay and the rest.
- **SHOW**: *Works offline* / *Uses EDSM / Spansh*, *Hide installed*, *Translated into my language*.
- **Search** looks in names, authors, categories, descriptions and tags. The tabs sort by **All**, **New this week**,
  **Recently updated** or **A – Z**.

Click a card for its details: a picture, what it does, **what it can do** (whether it goes online, which sites),
what's new in this version, the languages it comes in, its size and the oldest app version it needs.

## Installing

Click **Install**. The files are downloaded from the gallery, each one checked against the gallery's list (size and
fingerprint), and nothing is put in your `Addons` folder until every file has arrived and passed. Then **Add to
dashboard** puts a copy of the module on the current page, or find it later in **MODULES → + Add** under its
category.

Every addon in the gallery has been checked automatically and reviewed before it was listed. Addons only run inside
the app's sandbox: they can't read your files, and the only websites they can reach are EDSM and Spansh, through the
app, and only if the addon says so (the gallery shows it).

**Layouts and missing addons:** a layout (or a dashboard restored from a backup) that uses addons you don't have
shows an install card where each missing module goes, and the app offers to install them from the gallery.

## Updating

When a newer version is in the gallery, its card shows **Update 1.0 → 1.1**, and a notification tells you a little
after start-up. **⬆ Updates** lists them all, with **Update all**. Anything the module had saved (its totals,
settings, history) is kept through an update.

## Removing

Open the addon in the gallery and click **Remove**. Its folder is deleted, and any copies on your dashboard say the
folder is missing until you close them. The app remembers you removed it, so it isn't put back by itself at start-up;
installing it again brings it back.

## Using a module

- **Add copies:** most addons work as several copies at once (two Kill Trackers, one for "this session" and one for
  "all time"). Each copy keeps its own settings and saved data.
- **⚙ Settings:** addons with options have a ⚙ button on the module's title bar.
- **🌐 Language:** an addon that comes in several languages has a 🌐 button on its title bar: pick *Same as the app*
  or any language the addon brings, even one the app itself isn't translated into.
- **Move, resize, pop out:** like any module. Many addons change their layout to fit narrow columns and wide rows.

## Installing from a link

An addon that isn't in the gallery (someone's work in progress, say) can be installed from its GitHub link:
**GALLERY → ⇩ From a link**, paste the repository or folder link, and the app shows what's in it before anything is
installed. Only install addons from people you trust: they haven't been through the gallery's review. They're listed
under **⇩ From links**, where the app also checks them for updates.

## Your own copies

- Addons live in the `Addons` folder next to `EliteCompanion.exe`, one folder each.
- **SETTINGS → FILES → Back up everything** includes every installed addon and everything they've saved, so a restore on a new PC brings
  them all back.
