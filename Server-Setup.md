# Prerequisites
You need to setup simple voice chat first! Luckily, setting it up is the hardest part and there are plenty of helpful tutorials out there. See the [official guide](https://modrepo.de/minecraft/voicechat/wiki/server_setup).

# censorcraft-server.toml
Similar to other mods, CensorCraft uses a server config file located at `your_world/serverconfig/censorcraft-server.toml`. Don't worry if you've never used config files before, as the format is very intuitive. Most settings have explanatory comments above them (marked with `#`), but here are the most important ones:

## `global_taboos`
Words (or phrases) that cause [punishments](#punishments) are called **taboos**. `global_taboos` represents the list of taboos that will cause any enabled punishment to be triggered. To add items to this list, simply add entries to the array surrounded by double quotes, like this:

```toml
global_taboos=["boom", "chicken jockey", "another forbidden phrase"]
```

Note that capitalizations don't matter.

### Tips for picking taboos
When you have a taboo in mind that you want to add, you should find out what the model gives you when you try to say the word in-game (especially if it's niche). You can do this by enabling **Show transcriptions** in the mod config menu on the client side. This is to compensate for transcription inaccuracies and taboos that are/have homophones.

## `preferred_model`
Besides `global_taboos`, this is the other most important setting. *Models* are what CensorCraft uses under the hood to transcribe speech-to-text. When players join your world, they'll be asked to download the model to their local machine. By default, its set to `base.en`, which is an English-only transcription model (indicated by the `.en` suffix) that offers decent results. You should only change this setting if you want to support different languages or tinker with the quality of transcriptions for players – but the entry **MUST** be set to one of the models defined [here](https://www.github.com/ggml-org/whisper.cpp/blob/master/models/README.md#available-models), otherwise players won't be able to join your world.

## Live updates
Most changes you make to this file will update live, but this is **not true for all settings** (the notable exception being `preferred_model`, where players will need to leave / rejoin your world). This means that (most of the time), you don't have to restart the server if you decide to change something.

## Misconfigurations
If you make a mistake, the game will attempt to auto-correct the file and create a backup of the bad config and suffix it with `.bak` in the same directory. The backup file does nothing but serve as a helpful reference to fix the original config, since auto-corrections will overwrite some of your changes. Note that due to library limitations, punishment settings **do not** have auto-correction capabilities and misconfigurations usually result in your changes simply not working.

# Punishments
All punishment-related settings are at the bottom of the config file.

## Structure
Take a look at the structure for each punishment type:

```toml
[[punishment_name]]
	enable = false
	# List of punishment-specific forbidden words and phrases (case-insensitive)
	taboo = [""]
	# Global taboos don't trigger this punishment
	ignore_global_taboos = false
```

### `enable`
Must be set to true for the punishment to be active.

### `taboo`
> Wait... *another* taboo array?

Yes! This is where you can define **punishment-specific** taboos.

### `ignore_global_taboos`
By default, the punishment-specific `taboo` array is used in conjunction with `global_taboos`, meaning all global taboos will apply along with any additional taboos you add to the array. However, if you don't want global taboos to apply, set this to true to only use `taboo`.

## Duplicates
Each punishment is marked with double square brackets (i.e. `[[lightning]]`). In TOML, this denotes an "array of tables", meaning you can copy and paste a punishment of the same name as many times as you want. You might find this useful if you want one `taboo` to map to a punishment with a certain configuration, and another to map to the same punishment type but with a different configuration. Here's an example configuration that takes advantage of this:

```toml
[[entities]]
	enable = true
	# List of punishment-specific forbidden words and phrases (case-insensitive)
	taboo = ["i hate the warden"]
	# Global taboos don't trigger this punishment
	ignore_global_taboos = false
	# Entities to spawn on the player
	# Allowed list (case-insensitive, duplicates allowed): acacia_boat, acacia_chest_boat, allay, ...
	entities = ["warden"]
	# Number of times the entire list will be spawned
	# Range: 1 ~ 2147483647
	quantity = 1
[[entities]]
	enable = true
	# List of punishment-specific forbidden words and phrases (case-insensitive)
	taboo = ["skeletons are so annoying"]
	# Global taboos don't trigger this punishment
	ignore_global_taboos = false
	# Entities to spawn on the player
	# Allowed list (case-insensitive, duplicates allowed): acacia_boat, acacia_chest_boat, allay, ...
	entities = ["skeleton"]
	# Number of times the entire list will be spawned
	# Range: 1 ~ 2147483647
	quantity = 1
```

In this example, the `[[entities]]` punishment is included twice to make different taboos map to summoning their own entities. So it's possible to say, "skeletons are so annoying" and summon a skeleton, while also possible to say "I hate the warden" and summon the warden.
