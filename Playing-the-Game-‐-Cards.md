# Types of Cards

| Card Type | Effect                                                             |
|-----------|--------------------------------------------------------------------|
| Passive   | Grants a permanent effect                                          |
| Attack    | Damages Enemies                                                    |
| Ability   | Grants an effect other than a permanent effect or damaging enemies |
| Chaos     | Detrimental to the player                                          |

# Keywords
| Keyword        | Meaning                                                                                                                                                             |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Auto**       | When the specified condition is met, the card will automatically be played. Unless otherwise mentioned, this is only active when the card is in your hand           |
| **Charges**    | When played with more than 1 charge remaining, this card will lose 1 charge instead of being discarded                                                              |
| **Channel**    | Before being played, the player must focus on playing the card without interruption. Attacking, moving, being damaged, block broken, etc. will interrupt channeling |
| **Condition**  | When the specified condition is **not** met, the card cannot be played (manually or automatically)                                                                  |
| **Echo**       | After being played, this card is shuffled into your draw pile, and its cost is increased by 1                                                                       |
| **Ephemeral**  | After being played, this card is removed from the game instead of going to your discard pile. Takes priority over **Echo**                                          |
| **Primordial** | Placed on the top of the deck at the start of the game                                                                                                              |
| **Retain**     | Specifies an effect that is only granted by this card while it is in your hand                                                                                      |
| **Unplayable** | This card cannot be played **manually** (but can still be played automatically)                                                                                     |


# Anatomy of a Card
<img src="https://github.com/Vermintide-Analytics/Enigma/assets/87454156/c061f8c0-fddf-41b5-82a0-b02e3d10e569" alt="image" width="50%" height="auto">

+ Some cards will also have a duration, which will be displayed at the top left of the card, similar to the warpstone cost.
+ Some cards will cost X instead of a specific number. When played, you will spend all of your warpstone, changing the effect of the card based on how much was spent.

# Other Terms

+ **Fizzle** - When a card is played automatically (i.e. as a result of another card's effect) and something would normally prevent it from being played (not having enough warpstone, or the card's condition is not met), the card will "fizzle" instead of being played. The card's effects and keywords will be completely ignored, meaning that the card will go to the discard pile even if it has the "Echo" or "Ephemeral" keywords. Cards with effects that trigger when a card is played will still react to a card fizzling in the same way

# Next Steps

Check out [this page](Playing-the-Game+‐+Decks) to learn about how decks work in Enigma.