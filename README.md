# GTA 6 Cheats Data

`cheats.json` is the source of truth for the GTA 6 cheats companion app.
The app downloads it from:

https://raw.githubusercontent.com/Yosifz8/gta6-cheats-data/main/cheats.json

On every sync the app makes its list match this file exactly: new `id`s are added,
existing ones are updated, and cheats or categories removed here are removed in the app.

## Editing

- `categories`: the filter tabs (`id`, `title`, `tint` hex, `sortOrder`). Add one to add a tab.
- `cheats`: each needs a unique `id`, a `category` matching a category `id`, an SF Symbol
  name in `symbol`, a `tint` hex, `status` (`confirmed` or `codeUnknown`), and `sequence`
  (D-pad buttons such as `"up"`, `"left"`, or `null` when the code is unknown).
- An empty `cheats` list is rejected by the app, so a bad push can't wipe it.
- GitHub's raw links can take about 5 minutes to show a new push.
