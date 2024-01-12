# Overview

This guide will show you from start to finish how to make a simple card. The card will be called "Remedy" and, when played, will heal the player for 10 health and draw another card. Afterwards, we will also create a pre-defined deck which has 20 instances of this new card.

## Setting Up the Mod

- Follow the steps to create a new Vermintide 2 mod. For this example, the mod will be called "MyMod" and the card pack will be called "My Card Pack"
- Make sure your mod comes *after* (below) Enigma in your mod load order
- Open up the main lua file of that mod, and paste the following
- Be sure to replace "MyMod" with the id of your mod

```lua
-- Your mod
local mod = get_mod("MyMod")

-- Enigma
local enigma = get_mod("Enigma")

-- Tell Enigma that your mod wants to define new cards or pre-built decks. It will return a table with functions for defining card packs and pre-built decks.
local my_mod_enigma = enigma.managers.mod:register_mod("MyMod")
```

## Creating a Card Pack

- Now that you have told Enigma that your mod would like to create card packs and/or create pre-defined decks, you can use `my_mod_enigma` to do so

```lua
-- Define a new card pack
local card_pack_id = "my_mod_card_pack"
local card_pack_name = "my_mod_card_pack"
local my_card_pack = my_mod_enigma.register_card_pack(card_pack_id, card_pack_name)
```

- Note that we set `card_pack_name` to `"my_mod_card_pack"`. This must be defined in your mod's localization table, which we will get to later.

## Creating Cards

- You've defined a card pack but that does not mean anything to the player until you define some cards for it. You can use `my_card_pack` to do so
- There are four types of cards in Enigma (Ability, Attack, Chaos, Passive), and first we need to decide what type our new card should be. Since this card causes some immediate effect when played that does not damage enemies, it should be an Ability card. So, we will use `my_card_pack.register_ability_cards`

```lua
my_card_pack.register_ability_cards({
    remedy = {
        rarity = enigma.CARD_RARITY.common,
        cost = 1,
    }
})
```

- That is the minimum you need to define a new card, let's break it down by line:
- `remedy = {` - "remedy" is the card ID. This must be unique between all cards in a card pack.
- `rarity = enigma.CARD_RARITY.common,` - Set the card's rarity to "common." Enigma has four rarities (common, rare, epic, legendary)
- `cost = 1,` - Set the card's Warpstone cost to 1. This value can be a non-negative integer OR it can be the string "X"

- As defined above, the card will be shown to the player, but it won't do anything, and it won't tell the player what it does. It should look like this:
<img src="https://github.com/Vermintide-Analytics/Enigma/assets/87454156/81c9f068-9acb-4925-86da-2bec4bafd821" alt="image" width="30%" height="auto">

## Giving the Card some Text

- In the example image above, there are 3 things wrong.
  - The card name (top) is not "Remedy"
  - The card pack (bottom) is not "My Card Pack"
  - The card does not tell the player what it does

- To fix these things, we will start by adding a new property to our card. Paste this inside the card code (inside the table `remedy = { ... }`)

```lua
        description_lines = {
            {
                format = "my_mod_card_pack_remedy_description",
                parameters = { 10 }
            }
        },
```

- Now we need to add to our mod's localization lua file. Paste the following in the return table (NOTE! This only sets *English* localization strings. If you play in a different language, you will need to add different entries here to see results):

```lua
    my_mod_card_pack = {
        en = "My Card Pack"
    },

    my_mod_card_pack_remedy = {
        en = "Remedy"
    },
    my_mod_card_pack_remedy_description = {
        en = "Restore %i Health\nDraw a card"
    },
```

- With the description added to the card and the localization strings defined, the card should now look like this:
<img src="https://github.com/Vermintide-Analytics/Enigma/assets/87454156/40a51b3c-da96-4fed-93a6-361bca09c4aa" alt="image" width="30%" height="auto">

## Making the Card Work

- Now that the card tells the player what it does, it's time to make it actually do that. Paste the following in the card definition:

```lua
        on_play_server = function(card)
            local us = card.context.unit
            enigma:heal(us, 10, us)
        end,
        on_play_local = function(card)
            enigma.managers.game:draw_card()
        end,
```

- Breakdown:
  - `on_play_server = function(card)` - This function is called only on the server when a player plays this card. The parameter `card` is the instance of the card that was played.
  - `local us = card.context.unit` - For easier to read code, define `us` as the unit of the player who is playing this card
  - `enigma:heal(us, 10, us)` - Heal the player for 10 health, attributing the healing to themselves
  - `on_play_local = function(card)` - This function is called only for the local player who plays this card.
  - `enigma.managers.game:draw_card()` - Tell Enigma to attempt to draw a card for this player. This will not require the player to pay a card draw cost

- The resulting main lua file should look like this:
```lua
local mod = get_mod("Enigma Card Pack Example")

local enigma = get_mod("Enigma")

local my_mod_enigma = enigma.managers.mod:register_mod("Enigma Card Pack Example")

local card_pack_id = "my_mod_card_pack"
local card_pack_name = "my_mod_card_pack"
local my_card_pack = my_mod_enigma.register_card_pack(card_pack_id, card_pack_name)

my_card_pack.register_ability_cards({
    remedy = {
        rarity = enigma.CARD_RARITY.common,
        cost = 1,
        on_play_server = function(card)
            local us = card.context.unit
            enigma:heal(us, 10, us)
        end,
        on_play_local = function(card)
            enigma.managers.game:draw_card()
        end,
        description_lines = {
            {
                format = "my_mod_card_pack_remedy_description",
                parameters = { 10 }
            }
        },
    },
})
```

## Finishing Touches

- Though it is not required, the card ought to have some art to help players distinguish it from other cards. To do this, follow the Vermintide modding steps to add custom textures, injecting them into the `ingame_ui` ui renderer. Then, set the card's `texture` property to the texture ID. Remember that texture IDs must be unique among ALL textures, not just textures from your mod, so it's a good idea to prefix your textures with your mod name or something else unique.

## Pre-Defined Decks

- Creating a Pre-Defined deck that contains 20 of our new "Remedy" card is fairly simple. Paste the following in your main lua file:

```lua
local prebuilt_deck_name = "My Cool Deck"
local game_mode = "adventure" -- "adventure" for standard games, "deus" for Chaos Wastes
my_mod_enigma.register_prebuilt_deck(prebuilt_deck_name, game_mode, {
    "my_mod_card_pack/remedy",
    "my_mod_card_pack/remedy",
    "my_mod_card_pack/remedy"
    -- 17 more
})
```

- Once added to Enigma, card IDs are prefixed with the card pack name and a slash to prevent ID clashes with other card packs. This is why the ID to add a Remedy card is `my_mod_card_pack/remedy` and not just `remedy`