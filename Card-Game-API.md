The Enigma "Card Game Manager" can be found using: `local game = enigma.managers.game`

# Properties

Player-specific data is stored in two properties `local_data` and `peer_data`:
+ `local_data` - table
  + `player` - BulldozerPlayer or RemotePlayer
  + `unit` - Unit
  + `deck_name` - string
  + `draw_pile` - table (array)
  + `hand` - table (array)
  + `discard_pile` - table (array)
  + `out_of_play_pile` - table (array)
  + `available_card_draws` - number
  + `card_draw_gain_multiplier` - number
  + `peer_id`

+ `peer_data` - table
  + For each peer, `peer_data[peer_id]` is defined as a table with the same structure as `local_data`

+ `data_by_unit` - table
  + Allows finding the corresponding `local_data` or `peer_data` instance starting with a `unit`
  + Whenever a BulldozerPlayer is assigned to `local_data` or a RemotePlayer is assigned to one of the tables in `peer_data`, `data_by_unit[player_unit]` is set to that data

# Functions

| Function                               | Parameters                                                                                                | Output                                         | Notes                                                                                                                                                                                       |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `game:active_channel`                  |                                                                                                           | `channel_data` (table?)                        |                                                                                                                                                                                             |
| `game:add_new_card_to_hand`            | `card_id` (string)                                                                                        | `success` (boolean)<br>`fail_reason` (string?) |                                                                                                                                                                                             |
| `game:cancel_channel`                  |                                                                                                           |                                                |                                                                                                                                                                                             |
| `game:is_in_game`                      |                                                                                                           | `in_game` (boolean)                            |                                                                                                                                                                                             |
| `game:shuffle_card_into_draw_pile`     | `card` (table)                                                                                            | `success` (boolean)<br>`fail_reason` (string?) |                                                                                                                                                                                             |
| `game:shuffle_new_card_into_draw_pile` | `card_id` (string)                                                                                        | `success` (boolean)<br>`fail_reason` (string?) |                                                                                                                                                                                             |
| `game:discard_card`                    | `card` (table)<br>`discard_type` (string?) Default "auto"                                                 | `success` (boolean)<br>`fail_reason` (string?) | `discard_type` either "manual" or "auto"                                                                                                                                                    |
| `game:discard_card_from_draw_pile`     | `index` (number)<br>`discard_type` (string?) Default "auto"                                               | `success` (boolean)<br>`fail_reason` (string?) |                                                                                                                                                                                             |
| `game:discard_card_from_hand`          | `index` (number)<br>`discard_type` (string?) Default "auto"                                               | `success` (boolean)<br>`fail_reason` (string?) |                                                                                                                                                                                             |
| `game:draw_card`                       | `pay_card_draw` (boolean?)                                                                                | `success` (boolean)<br>`fail_reason` (string?) | If `pay_card_draw` is true, the card draw cost will be applied as if the player had drawn a card manually (which also means it will not work if the player does not have enough card draws) |
| `game:play_card`                       | `card` (table)<br>`skip_warpstone_cost` (boolean?) Default false<br>`play_type` (string) Default "auto"   | `success` (boolean)<br>`fail_reason` (string?) | `play_type` either "manual" or "auto"                                                                                                                                                       |
| `game:play_card_from_draw_pile`        | `index` (number)<br>`skip_warpstone_cost` (boolean?) Default false                                        | `success` (boolean)<br>`fail_reason` (string?) |                                                                                                                                                                                             |
| `game:play_card_from_hand`             | `index` (number)<br>`skip_warpstone_cost` (boolean?) Default false<br>`play_type` (string) Default "auto" | `success` (boolean)<br>`fail_reason` (string?) | `play_type` either "manual" or "auto"                                                                                                                                                       |