Welcome to the SCPSL_Smod_LaterJoin wiki!

### Config
Config Option | Value Type | Default Value | Description
-- | :--: | :--: | --
**`lj_time`** | Integer | 30 | amount of time it will allow people to join the round after it has started, -1 for no time limit.
**`lj_FillerTeamQueue`** | Integer list | empty | Allows you to have multiple filler team IDs in a looping list.
**`lj_InfAutoRespawn`** | Boolean | false | Enable automatic re-spawn mode / deathmatch mode.
**`lj_InfAutoRespawn_delay`** | Integer | 5 | amount of seconds between re-spawns when deathmatch mode is enabled.
**`lj_InfAutoRespawn_queue`** | Integer list | empty | Allows you to have multiple team IDs in a looping list used only for the deathmatch respawns.

### Commands
Command | Arguments | Description
-- | :--: | --
**`lj_toggle`** | none | Toggles the Late Joins function of the plugin.
**`lj_deathmatch`** | none | Toggles deathmatch mode for the current round.