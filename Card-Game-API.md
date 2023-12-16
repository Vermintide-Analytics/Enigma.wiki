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

# Functions

+ `card_game:active_channel()` -> `table?` active channel data (if channeling)
+ `card_game:cancel_channel()`
+ `card_game:is_in_game()` -> `boolean` in game
+ `card_game:shuffle_card_into_draw_pile(card)` -> `boolean` success, `string?` failure reason
  + `card` - the card to shuffle into the draw pile
+ `card_game:shuffle_new_card_into_draw_pile(card_id)` -> `boolean` success, `string?` failure reason
  + `card_id` - `string` the id of the card to create an shuffle into the draw pile
+ `card_game:try_discard_card(card, discard_type)` -> `boolean` success, `string?` failure reason
  + `card` - the card to discard
  + `discard_type` - `string?` either `manual` or `auto`. Default: `auto`
+ `card_game:try_discard_card_from_draw_pile(index, discard_type)` -> `boolean` success, `string?` failure reason
  + `index` - index of the desired card in the draw pile to discard
  + `discard_type` - `string?` either `manual` or `auto`. Default: `auto`
+ `card_game:try_discard_card_from_hand(index, discard_type)` -> `boolean` success, `string?` failure reason
  + `index` - index of the desired card in the hand to discard
  + `discard_type` - `string?` either `manual` or `auto`. Default: `auto`
+ `card_game:try_draw_card(free)` -> `boolean` success, `string?` failure reason
  + `free` - `boolean` if true, skip paying the card draw cost
+ `card_game:try_play_card(card, skip_warpstone_cost, play_type)` -> `boolean` success, `string?` failure reason
  + `card` - the card to play
  + `skip_warpstone_cost` - `boolean` if true, skip paying the card's warpstone cost
  + `play_type` - `string?` either `manual` or `auto`. Default: `auto`
+ `card_game:try_play_card_from_draw_pile(index, skip_warpstone_cost)` -> `boolean` success, `string?` failure reason
  + `index` - index of the desired card in the draw pile to play
  + `skip_warpstone_cost` - `boolean` if true, skip paying the card's warpstone cost
+ `card_game:try_play_card_from_hand(index, skip_warpstone_cost, play_type)` -> `boolean` success, `string?` failure reason
  + `index` - index of the desired card in the hand to play
  + `skip_warpstone_cost` - `boolean` if true, skip paying the card's warpstone cost
  + `play_type` - `string?` either `manual` or `auto`. Default: `auto`