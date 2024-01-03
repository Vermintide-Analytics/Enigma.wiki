The Enigma "Buff Manager" can be found using: `local buff = enigma.managers.buff`

# Functions

| Function           | Parameters                                                                                                                          | Output | Notes                                                                                                                                                                                                       |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `buff:update_stat` | `unit` - unit to buff<br>`stat` - stat name<br>`difference` - value to add                                                          |        | `unit` must be a unit that the buff manager is tracking<br>`stat` can be a custom stat name or a built-in stat                                                                                              |
| `buff:surge_stat`  | `unit` - unit to buff<br>`stat` - stat name<br>`difference` - value to add (then remove later)<br>`duration` - seconds of buff time |        | `unit` must be a unit that the buff manager is tracking<br>`stat` can be a custom stat name or a built-in stat<br><br>The buff manager will automatically remove the added value at the end of the duration |

# Stats

## Custom

All `chance_*` stats work in a 0-1 scale. 0 or lower is a 0% chance. 1 or higher is 100% chance
| Stat                                    | Default | Context | Notes                                                                                                                      |
|-----------------------------------------|---------|---------|----------------------------------------------------------------------------------------------------------------------------|
| `added_card_cost`                       | 0       | local   | Adds or subtracts a flat warpstone cost to play all cards. Should always be an integer, and cards cannot cost less than 0. |
| `added_card_cost_ability`               | 0       | local   | Adds or subtracts a flat warpstone cost to play ability cards.                                                             |
| `added_card_cost_attack`                | 0       | local   | Adds or subtracts a flat warpstone cost to play attack cards.                                                              |
| `added_card_cost_chaos`                 | 0       | local   | Adds or subtracts a flat warpstone cost to play chaos cards.                                                               |
| `added_card_cost_passive`               | 0       | local   | Adds or subtracts a flat warpstone cost to play passive cards.                                                             |
| `attack_card_power_multiplier`          | 1       | server  |                                                                                                                            |
| `cannot_use_career_skill`               | 0       | local   | If greater than 0, player is prevented from using their career skill                                                       |
| `card_draw_multiplier`                  | 1       | local   |                                                                                                                            |
| `chance_ignore_assassin`                | 0       | server  | If procced, instantly executes the assassin that attempted to disable you                                                  |
| `chance_ignore_blightstormer`           | 0       |         |                                                                                                                            |
| `chance_ignore_fire_rat`                | 0       |         |                                                                                                                            |
| `chance_ignore_globadier`               | 0       |         |                                                                                                                            |
| `chance_ignore_gunner`                  | 0       |         |                                                                                                                            |
| `chance_ignore_leech`                   | 0       | server  | If procced, instantly executes the leech that attempted to disable you                                                     |
| `chance_ignore_packmaster`              | 0       | server  | If procced, instantly executes the packmaster that attempted to disable you                                                |
| `chance_instantly_slay_man_sized_enemy` | 0       |         |                                                                                                                            |
| `dodge_range`                           | 1       | local   |                                                                                                                            |
| `dodge_speed`                           | 1       | local   |                                                                                                                            |
| `temporary_healing_received`            | 1       | server  |                                                                                                                            |
| `warp_dust_multiplier`                  | 1       | local   |                                                                                                                            |