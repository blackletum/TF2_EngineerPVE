# One Thousand Engineers

[![Tests](https://github.com/MoonlyDays/TF2_EngineerPVE/actions/workflows/run-tests.yml/badge.svg?branch=master)](https://github.com/MoonlyDays/TF2_EngineerPVE/actions/workflows/run-tests.yml)
[![Release](https://img.shields.io/github/v/release/MoonlyDays/TF2_EngineerPVE)](https://github.com/MoonlyDays/TF2_EngineerPVE/releases/latest)
[![SourceMod](https://img.shields.io/badge/SourceMod-1.12-orange)](https://www.sourcemod.net/downloads.php?branch=stable)
[![License](https://img.shields.io/github/license/MoonlyDays/TF2_EngineerPVE)](LICENSE)

A PVE gamemode for Team Fortress 2: human players on BLU against an army of Engineer bots on RED.

Designed by Uncle Dane for the Uncletopia servers. Up to 12 human players join BLU and have to fight through the
sentries, dispensers and teleporters of a RED team made entirely of Engineer bots. It plays best on Payload and
Attack/Defend maps.

The bots are ordinary `tf_bot` players. The plugin fills RED with them, gives them names, weapons, cosmetics and
attributes from a config file, and keeps humans on BLU:

```sourcepawn
UncleDanePVE
{
	Count       16          // bots on RED
	Difficulty  3           // tf_bot_difficulty
	Class       "engineer"

	Weapons
	{
		Primary
		{
			Weapon 199      // Shotgun
			Weapon 527      // Widowmaker
		}
	}
}
```

## Installing

Download the latest build from the [releases page](https://github.com/MoonlyDays/TF2_EngineerPVE/releases) and copy
its folders into `tf/addons/sourcemod/`:

```shell
addons/sourcemod/plugins/tf_engipve.smx
addons/sourcemod/configs/tf_engipve.cfg
addons/sourcemod/gamedata/tf2.engipve.txt
```

The plugin needs three extensions installed on the server:

| Extension                                                     | Used for                                    |
| ------------------------------------------------------------- | ------------------------------------------- |
| [TF2Attributes](https://github.com/FlaminSarge/tf2attributes) | Applying attributes to bots and their items |
| [TF2 Econ Data](https://github.com/nosoop/SM-TFEconData)      | Looking up item definitions and classes     |
| [TF2Items](https://github.com/asherkin/TF2Items)              | Giving bots weapons and cosmetics           |

## Configuration

The bots are configured in `configs/tf_engipve.cfg`. Run `sm_engipve_reload` after editing it to apply the changes
without restarting the map.

| Key          | Description                                                                       |
| ------------ | --------------------------------------------------------------------------------- |
| `Names`      | The names bots use                                                                |
| `Count`      | How many bots to fill RED with                                                    |
| `Difficulty` | The `tf_bot_difficulty` value for the bots                                        |
| `Class`      | The class bots play                                                               |
| `Attributes` | Attributes applied to the bot itself                                              |
| `Weapons`    | Weapons per slot (`Primary`, `Melee`, ...). Each bot picks one at random per slot |
| `Cosmetics`  | Cosmetics every bot wears                                                         |

A weapon or cosmetic is either a bare item index or a block with its own attributes:

```sourcepawn
Melee
{
	Weapon
	{
		Index 7         // Wrench

		Attributes
		{
			"fire rate bonus" 0.6
		}
	}
}
```

### ConVars

| ConVar                                 | Default | Description                                                        |
| -------------------------------------- | ------- | ------------------------------------------------------------------ |
| `sm_engipve_allow_respawnroom_build`   | `1`     | Lets human Engineers build inside respawn rooms                    |
| `sm_engipve_bot_sapper_insta_remove`   | `1`     | Bots remove a sapper with a single wrench hit                      |
| `sm_engipve_respawn_bots_on_round_end` | `0`     | Respawns bots instantly when the round ends                        |
| `sm_engipve_clear_gibs`                | `1`     | Removes building gibs to save edicts                               |
| `sm_engipve_spy_capblock_time`         | `20`    | Seconds Spies can't capture after a point is taken. Off on Payload |

### Commands

| Command             | Access    | Description                      |
| ------------------- | --------- | -------------------------------- |
| `sm_engipve_reload` | Changemap | Reloads `configs/tf_engipve.cfg` |
| `sm_becomeengibot`  | Root      | 🤫                                |

## Testing

The plugin is tested with [sptest](https://github.com/ampersoftware/sptest), which compiles it with the real
SourcePawn compiler and runs it on a fake SourceMod server, so no game server is needed. Tests live in
`scripting/tf_engipve_test.sp`, and `sptest.json` pulls in the extension includes:

```shell
sptest test ./scripting/...              # run every test
sptest test --coverage ./scripting/...   # also report which lines the tests missed
```

The same tests run in CI on every pull request and push to `master`.

## Contributing

Open a pull request with your change. The maintainers review it and merge it if it fits the project's goals.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
