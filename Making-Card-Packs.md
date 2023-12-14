Enigma supports other mods defining new cards via a "Card Pack" system. Other mods can define any number of Card Packs, which each contain their card definitions.

Enigma also allows mods to define pre-built decks (decks which the player can equip but not edit) in a similar way.

These mods should come after Enigma in the mod load order.

# Code

```lua
-- Your mod
local mod = get_mod("MyMod")

-- Enigma
local enigma = get_mod("Enigma")

-- Tell Enigma that your mod wants to define new cards or pre-built decks. It will return a table with functions for defining card packs and pre-built decks.
local my_mod_enigma = enigma.managers.mod:register_mod("MyMod")

-- Define a new card pack
local card_pack_id = "my_card_pack"
local card_pack_name = "card_pack_name_localization_id"
local my_card_pack = my_mod_enigma.register_card_pack(card_pack_id, card_pack_name)

-- my_card_pack has these functions:
--   register_passive_cards
--   register_attack_cards
--   register_ability_cards
--   register_chaos_cards
--
-- They each take a list of cards as the only parameter

-- Define a new pre-built deck
local prebuilt_deck_name = "My Cool Deck"
local game_mode = "adventure" -- "adventure" for standard games, "deus" for Chaos Wastes
my_mod_enigma.register_prebuilt_deck(prebuilt_deck_name, game_mode, {
    "my_card_pack/card1",
    "my_card_pack/card2",
    "my_card_pack/card3"
    -- ...
})
```