# Contributing

Thanks for helping out. Bug fixes, gamedata updates, new config options and tests are all welcome. For a larger
change to how the gamemode plays, open an issue first so it can be discussed before you write the code.

## Getting set up

The plugin is a single file, `scripting/tf_engipve.sp`. Besides SourceMod 1.12 it needs the includes of three
extensions:

- [TF2Attributes](https://github.com/FlaminSarge/tf2attributes)
- [TF2 Econ Data](https://github.com/nosoop/SM-TFEconData)
- [TF2Items](https://github.com/asherkin/TF2Items)

To compile it yourself, put those includes next to the SourceMod ones and run `spcomp`:

```shell
spcomp -i include scripting/tf_engipve.sp -o tf_engipve.smx
```

To try a change in game, copy `tf_engipve.smx`, `configs/tf_engipve.cfg` and `gamedata/tf2.engipve.txt` into a test
server's `addons/sourcemod/` with the three extensions installed.

## Running the tests

The tests use [sptest](https://github.com/ampersoftware/sptest). It compiles the plugin with the real SourcePawn
compiler and runs it on a fake SourceMod server, so you don't need a game server. Install it with Go:

```shell
go install github.com/ampersoftware/sptest/cmd/sptest@latest
```

Then run the tests from the repository root. `sptest.json` sets the SourceMod version and downloads the extension
includes for you:

```shell
sptest test ./scripting/...              # run every test
sptest test --coverage ./scripting/...   # also report which lines the tests missed
```

The tests live in `scripting/tf_engipve_test.sp`. Each `Test_` function covers one behaviour and is named after it,
for example `Test_LoadsMeleeWeaponWithItsAttributes`. When you fix a bug or add an option, add a test that fails
without your change.

## Gamedata

The offsets and signatures the plugin uses are in `gamedata/tf2.engipve.txt`. Every Monday a workflow checks them
against the current TF2 build with [Blitz](https://blitz.mikusch.tf) and opens a pull request when they need to
change. If you update the gamedata by hand after a game update, say which entries changed and how you found the new
values.

## Pull requests

1. Branch off `master`.
2. Keep each pull request to one change, and describe what it fixes or adds and why.
3. Make sure the tests pass. They run automatically on every pull request.
4. Follow the style of the surrounding code: 4-space indentation, and `g_`, `sm_` and Hungarian prefixes as the
   plugin already uses them.

Don't edit `CHANGELOG.md` or `PLUGIN_VERSION`. The maintainer bumps the version when cutting a release, and the
changelog is generated from the release notes. Pull requests labelled `skip-changelog` are left out of those notes.

## Reporting bugs

Open an issue with the map, your SourceMod and extension versions, what you expected to happen and what happened
instead. Include any errors from `addons/sourcemod/logs/`.
