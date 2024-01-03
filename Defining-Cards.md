When you have defined a card pack, you get access to the following functions:
+ `register_passive_cards`
+ `register_attack_cards`
+ `register_ability_cards`
+ `register_chaos_cards`

They each take a table of card definitions. The index of each definition is the card ID, and must be unique within that card pack.

```lua
pack_handle.register_passive_cards({
    example_passive_card_1 = {
        ...
    },
    example_passive_card_2 = {
        ...
    },
})

pack_handle.register_attack_cards({
    example_attack_card_1 = {
        ...
    },
    example_attack_card_2 = {
        ...
    },
})
```

## **Required Properties**
The following properties **must** be defined for any card:
+ `rarity` - string `common|rare|epic|legendary`
+ `cost` - number OR "X"

Cards have many optional properties to define which allow for flexible behavior.

## **Keywords**
Defining any of these will show the keyword on the card automatically
+ `channel` - number (duration in seconds)
+ `charges` - number (starting charges)
+ `double_agent` - boolean
+ `echo` - boolean
+ `ephemeral` - boolean
+ `unplayable` - boolean
+ `warp_hungry` - number (duration in seconds)

## **Functions**
Most functions come with 3 versions that can be defined separately. These are `local`, `server`, and `remote`. The `local` version of the function is run for the player who "owns" the card. The `server` version is run on the host's version of the card. The `remote` version is run for all players other than the owner of the card. Note that this means that if you are the host, your cards will call both the `server` and `local` versions of functions. If someone else is the host, your cards in their game will call both the `server` and `remote` functions. The first parameter for each function is always the card itself.
+ `on_location_changed_local` `on_location_changed_server` `on_location_changed_remote` - Called after this card moves from one pile to another
  + Parameters:
    + `card`
    + `old_location` - string `draw_pile|hand|discard_pile|out_of_play_pile`
    + `new_location` - string `draw_pile|hand|discard_pile|out_of_play_pile`
+ `on_any_card_drawn_local` `on_any_card_drawn_server` `on_any_card_drawn_remote` - Called after any card is drawn
  + Parameters:
    + `card`
    + `drawn_card`
+ `on_any_card_played_local` `on_any_card_played_server` `on_any_card_played_remote` - Called after any card is played
  + Parameters:
    + `card`
    + `played_card`
+ `on_any_card_discarded_local` `on_any_card_discarded_server` `on_any_card_discarded_remote` - Called after any card is discarded
  + Parameters:
    + `card`
    + `discarded_card`
+ `on_game_start_local` `on_game_start_server` `on_game_start_remote` - Called when Enigma starts the game, before the first card is drawn
  + Parameters:
    + `card`
+ `update_local` `update_server` `update_remote` - Called every update
  + Parameters:
    + `card`
    + `dt`
+ `on_draw_local` `on_draw_server` `on_draw_remote` - Called after this card is drawn (moves from the draw pile to the hand)
  + Parameters:
    + `card`
+ `on_play_local` `on_play_server` `on_play_remote` - Called when this card is played
  + Parameters:
    + `card`
    + `play_type` - string `manual|auto`
    + `net_x_cost` - number? - For X-cost cards, this is the "effective" amount of warpstone spent, accounting for any added/subtracted cost of the card. For example, if a player has 3 warpstone and has "All cards cost -1 warpstone" when they play an X-cost card, the `net_x_cost` will be 4. This parameter will be `nil` when the card is not an X-cost card.
+ `on_discard_local` `on_discard_server` `on_discard_remote` - Called after this card is discarded (moves from any pile to the discard pile)
  + Parameters:
    + `card`
+ `on_property_synced` - Called in other players' versions of this card after the `sync_property` function is called
  + Parameters:
    + `card`
    + `property` - string
    + `value`

## **Display Properties**
+ `description_lines` - Standard card text, typically describes what happens when the card is played
+ `retain_descriptions` - Describes effects while the card is in your hand. Each entry comes with the header "Retain"
+ `auto_descriptions` - Describes when the card will be played automatically. Each entry comes with the header "Auto"
+ `condition_descriptions` - Describes when the card is allowed to be played manually. Each entry comes with the header "Condition"

Each display property is defined as a table containing a list of "string format" tables.
Example:
```lua
description_lines = {
    {
        format = "description_1_localization_id",
        parameters = { param_1, param_2 }
    },
    {
        format = "description_2_localization_id",
        parameters = { param_1, param_2 }
    },
}
```

## **Other Optional Properties**
+ `duration` - duration in seconds, if defined this will be displayed at the top left of the card
+ `name` - Localization ID of the card's name. Defaults to `card_pack_id .. "_" .. card_id`