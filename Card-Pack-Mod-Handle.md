# Initialization

Registering a mod with Enigma looks like this:
```lua
local enigma = get_mod("Enigma")
local enigma_mod_handle = enigma.managers.mod:register_mod("Enigma Card Pack Example")
```
`"Enigma Card Pack Example"` is the name of your mod (the same value you use in `local mod = get_mod("Enigma Card Pack Example")`. With this, you tell Enigma that your mod is interested in creating card packs or pre-built decks.

# Mod Handle

The returned value (`enigma_mod_handle` in the above example) is a table that contains some useful functions, detailed below:

| Function                 | Parameters                                                    | Output                     | Notes                                                                                                                                                                                                                                                                          |
|--------------------------|---------------------------------------------------------------|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `add_network_lookup`     | `network_lookup_table` (table)<br>`value` (string)            |                            | Does not *immediately* add the requested network lookup value, but Enigma will do it when all mods have been loaded. When Enigma does this, it will be in a deterministic order relative to other mods, meaning players can have a more flexible load order of card pack mods. |
| `register_card_pack`     | `id` (string)<br>`name` (string)                              | `card_pack_handle` (table) | `id` must be unique among card packs from ALL mods<br>`name` should be a localization key in your mod<br><br>The returned table provides functions for defining cards within the card pack                                                                                     |
| `register_prebuilt_deck` | `name` (string)<br>`game_mode` (string)<br>`card_ids` (table) |                            | `name` will NOT be localized, but this may change in the future<br>`game_mode` should be either "adventure" or "deus" (deus is Chaos Wastes)<br>`card_ids` should contain a list of strings which are card IDs. These will look like `[card_pack_id]/[card_id]`                |