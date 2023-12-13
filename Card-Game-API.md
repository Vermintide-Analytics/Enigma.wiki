The Enigma "Card Game Manager" can be found using: `local game = enigma.managers.card_game`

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