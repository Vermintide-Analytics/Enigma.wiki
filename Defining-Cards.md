When you have defined a card pack, you get access to the following functions:
+ `register_passive_cards`
+ `register_attack_cards`
+ `register_ability_cards`
+ `register_chaos_cards`

They each take a table of card definitions. The index of each definition is the card ID, and must be unique within that card pack.

NOTE: Other than Chaos cards, the only difference between the card types is what color they are. Enigma will allow you to define a passive card that instantly damages enemies or an attack card that simply grants a permanent effect. However, this may be confusing to the player, so it is generally advised that you follow the following guidelines when choosing what type your card should be:
+ Passive cards simply grant some permanent effect
+ Attack cards actively damage enemies
+ Chaos cards are cards that the player does NOT want. Barring special card interactions, they have a net-negative impact
+ Ability cards are everything that doesn't fit one of the above categories. Typically this means they have some immediate or duration effect that does not include damaging enemies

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

## Texture Properties

+ `texture` - string
+ `texture_tint` - Color tint to apply to the card image


## **Display Properties**
+ `name` - Localization ID of the card's name. If not specified, defaults to card_pack_id.."_"..card_id

+ Descriptions: each of these is defined as a table containing a list of "string format" tables.
  + `description_lines` - Standard card text, typically describes what happens when the card is played
  + `retain_descriptions` - Describes effects while the card is in your hand. Each entry comes with the header "Retain"
  + `auto_descriptions` - Describes when the card will be played automatically. Each entry comes with the header "Auto"
  + `condition_descriptions` - Describes when the card is allowed to be played manually. Each entry comes with the header "Condition"
  + Example:
```lua
description_lines = {
    {
        format = "description_1_localization_id",
        parameters = { param_1, param_2 },
        x_cost_parameters = { false, 1 }
    },
    {
        format = "description_2_localization_id",
        parameters = { param_1, param_2 }
    },
}
```
In the first entry, `x_cost_parameters` tells the card renderer that the 2nd parameter given when localizing `description_1_localization_id` should change to reflect the modified cost of an X-cost card. Suppose `description_1_localization_id` is "Discard %i card, then Draw %i cards." By default, since x_cost_parameters[2] is 1, this would show as "Discard 1 card, then Draw (X+1) cards." Suppose the card's cost is then modified in-game to cost 1 more. The description will automatically update to "Discard 1 card, then Draw X cards."

## **Sound Effect Properties**
+ `sounds_2D` - table of events and the sound event IDs to trigger. "2D" sounds are only audible to the local player
  + `on_draw`
  + `on_play`
  + `on_discard`
+ `sounds_3D` - table of events and the sound event IDs to trigger. "3D" sounds are played for all players, originating from the card owner's position
  + `on_draw`
  + `on_play`
  + `on_discard`

Example:
```lua
    sounds_2D = {
        on_play = "my_card_play_sound"
        on_draw = "my_card_draw_sound"
    }
```
If you require more flexible control over playing sounds, use [The Sound API](Sound+API)

## **Other Optional Properties**
+ `always_dirty` - set this flag to tell Enigma to re-draw this card every frame
+ `difficulty_scaling` - If this table is defined, at the time the card is created, specified number properties can be multiplied by given values in the table. For example, if you want your card to have a value called `some_value` that is 5 by default but scales up with difficulty, you would have the following snippet in your card definition:
```
some_value = 5,
difficulty_scaling = {
    some_value = {
        normal = 1,         -- Recruit
        hard = 1.5,         -- Veteran
        harder = 2.2,       -- Champion
        hardest = 3.3,      -- Legend
        cataclysm = 5.4,    -- Cataclysm
        cataclysm_2 = 6.4,  -- Cataclysm 2
        cataclysm_3 = 7.4,  -- Cataclysm 3
    },
},
```
Note: Attack cards have a default power scaling table (see [Balance Reference](https://github.com/Vermintide-Analytics/Enigma/wiki/Balance+Reference#approximate-difficulty-health-multipliers)) which you can override by defining a table `power_multiplier` within `difficulty_scaling`

+ `duration` - duration in seconds. Setting this on its own does not modify the card's behavior. It will do 2 things:
  + When the card is played, Enigma will add an entry to the card's `active_durations` table. For example, if a card with a duration if played twice in quick succession, that card's `active_durations` table will have 2 entries until they each individually expire. Querying the `active_durations` table is most useful when designing complex effects that occur in response to game events only while the card's duration is active.
  + A duration indicator be displayed at the top left of the card, for player convenience
+ `exclude_from_random_card_effects` - Prevent "random card" selection from picking this card
+ `fixed_cost` - If true, the card's cost cannot be modified, and will ignore +/- warpstone cost buffs that the player has, and any attempts to modify this card's cost will fail
+ `name` - Localization ID of the card's name. Defaults to `card_pack_id .. "_" .. card_id`
+ `related_cards` - Table of card IDs which should be considered "related" to this card. These will show up to the side when this card is shown in a large view.
+ `required_resource_packages` - Table (list) of resource package paths to load when an Enigma game starts.
  + An example of when this is useful is to load the `resource_packages/careers/bw_necromancer` package for any card that can summon skeletons. Otherwise the skeletons will be completely silent and the logs might be filled will "failed to play sound event" warnings

## **Keywords**
Defining any of these will show the keyword on the card automatically
+ `channel` - number (duration in seconds)
+ `charges` - number (starting charges)
+ `echo` - boolean
+ `ephemeral` - boolean
+ `primordial` - boolean
+ `unplayable` - boolean

## **Functions**
Most functions come with 3 versions that can be defined separately. These are `local`, `server`, and `remote`. The `local` version of the function is run for the player who "owns" the card. The `server` version is run on the host's version of the card. The `remote` version is run for all players other than the owner of the card. Note that this means that if you are the host, your cards will call both the `server` and `local` versions of functions. If someone else is the host, your cards in their game will call both the `server` and `remote` functions. The first parameter for each function is always the card itself.
| Callbacks                                                                                                     | Parameters                                                   | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `on_location_changed_local`<br>`on_location_changed_server`<br>`on_location_changed_remote`                   | `card`<br>`old_location` (string)<br>`new_location` (string) | Called AFTER a card has completed moving from one location to another, meaning it will already be in `new_location`.                                                                                                                                                                                                                                                                                                                        |
| `on_shuffle_into_draw_pile_local`<br>`on_shuffle_into_draw_pile_server`<br>`on_shuffle_into_draw_pile_remote` | `card`                                                       | Called AFTER the card has been shuffled into the draw pile.                                                                                                                                                                                                                                                                                                                                                                                 |
| `on_any_card_drawn_local`<br>`on_any_card_drawn_server`<br>`on_any_card_drawn_remote`                         | `card`<br>`drawn_card`                                       | Called for all cards AFTER any card is drawn                                                                                                                                                                                                                                                                                                                                                                                                |
| `on_any_card_fizzled_local`<br>`on_any_card_fizzled_server`<br>`on_any_card_fizzled_remote`                   | `card`                                                       | Called for all cards AFTER any card is fizzled                                                                                                                                                                                                                                                                                                                                                                                              |
| `on_any_card_played_local`<br>`on_any_card_played_server`<br>`on_any_card_played_remote`                      | `card`<br>`played_card`                                      | Called for all cards AFTER any card is played                                                                                                                                                                                                                                                                                                                                                                                               |
| `on_any_card_discarded_local`<br>`on_any_card_discarded_server`<br>`on_any_card_discarded_remote`             | `card`<br>`discarded_card`                                   | Called for all cards AFTER any card is discarded                                                                                                                                                                                                                                                                                                                                                                                            |
| `on_game_start_local`<br>`on_game_start_server`<br>`on_game_start_remote`                                     | `card`                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `update_local`<br>`update_server`<br>`update_remote`                                                          | `card`<br>`dt`                                               | Called for all cards EXCEPT cards in the out-of-play pile. If you want cards that are out of play to have a persistent effect every update, use `out_of_play_update_*` instead.                                                                                                                                                                                                                                                             |
| `out_of_play_update_local`<br>`out_of_play_update_server`<br>`out_of_play_update_remote`                      | `card`<br>`dt`                                               | Called only for cards in the out-of-play pile                                                                                                                                                                                                                                                                                                                                                                                               |
| `on_draw_local`<br>`on_draw_server`<br>`on_draw_remote`                                                       | `card`                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `on_fizzle_local`<br>`on_fizzle_server`<br>`on_fizzle_remote`                                                 | `card`                                                       | "Fizzle" is what happens when a card is played automatically, but something prevents that card from being played at that time (can't pay warpstone, card has the unplayable keyword, or card condition is not met).<br>When this happens, we do not trigger the card's `on_play` callbacks but we trigger these instead. Also we still trigger all cards' `on_any_card_played` callbacks, and after that also trigger `on_any_card_fizzled` |
| `on_play_local`<br>`on_play_server`<br>`on_play_remote`                                                       | `card`<br>`play_type` (string)<br>`net_x_cost` (number?)     | `play_type` - either "manual" or "auto"<br>`net_x_cost` - For X-cost cards, this is the "effective" amount of warpstone spent, accounting for any added/subtracted cost of the card. For example, if a player has 3 warpstone and has "All cards cost -1 warpstone" when they play an X-cost card, the `net_x_cost` will be 4. This parameter will be `nil` when the card is not an X-cost card.                                            |
| `on_discard_local`<br>`on_discard_server`<br>`on_discard_remote`                                              | `card`<br>`discard_type` (string)                            | `discard_type` - either "manual" or "auto"                                                                                                                                                                                                                                                                                                                                                                                                  |
| `on_property_synced`                                                                                          | `card`<br>`property` (string)<br>`value`                     |                                                                                                                                                                                                                                                                                                                                                                                                                                             |