# Initialization

Once you have a card pack mod handle (see [this page](Card+Pack+Mod+Handle)), you can define a card pack which will contain functions for defining cards. Suppose you named the card pack mod handle `enigma_mod_handle`

```lua
local card_pack_id = "my_mod_card_pack"
local card_pack_name = "my_mod_card_pack"
local card_pack_handle = enigma_mod_handle.register_card_pack(card_pack_id, card_pack_name)
```
`card_pack_name` should be a localization key in your mod.

# Card Pack Handle

The returned value (`card_pack_handle` in the above example) is a table that contains functions for adding cards to that card pack, detailed below:

| Function                 | Parameters                 | Output | Notes                                                                     |
|--------------------------|----------------------------|--------|---------------------------------------------------------------------------|
| `register_ability_cards` | `card_definitions` (table) |        | `card_definitions` should contain a list of tables, each one being a card |
| `register_attack_cards`  | `card_definitions` (table) |        | `card_definitions` should contain a list of tables, each one being a card |
| `register_chaos_cards`   | `card_definitions` (table) |        | `card_definitions` should contain a list of tables, each one being a card |
| `register_passive_cards` | `card_definitions` (table) |        | `card_definitions` should contain a list of tables, each one being a card |