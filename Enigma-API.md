# Math/Random

Enigma's random functions use Enigma's random seed. If you don't want to use that, use the game's existing random functions.
+ `enigma:n_random_indexes(array_size, n)` -> `table`
  + Returns a table of `n` unique random numbers in the range [1, array_size]
+ `enigma:random()` -> `number` [0,1)
+ `enigma:random_range(min, max)` -> `number` [min, max)
+ `enigma:random_range_int(min, max)` -> `number` [min, max]
+ `enigma:shuffle(array)`
+ `enigma:test_chance(chance)` -> `boolean` If chance is 0, this will always be false. If chance is 1, always true.

# Miscellaneous
+ `enigma:distance_between_units(unit_1, unit_2)` -> `number?`
+ `enigma:execute_man_sized_enemy(unit, executor)` -> `boolean`
+ `enigma:execute_unit(unit, executor)` -> `boolean`
+ `enigma:force_damage(unit, damage_amount, damager)`
+ `enigma:heal(unit, heal_amount, healer, heal_type)` (server only)
+ `enigma:game_mode()` -> `string` (adventure|deus)
+ `enigma:get_ai_units_around_unit(unit, radius)` -> `array[Unit]`
+ `enigma:get_ai_units_in_sphere(center, radius)` -> `array[Unit]`
+ `enigma:get_ammo_extension(unit)` -> `table?`
+ `enigma:get_player_and_bot_units_around_unit(unit, radius)` -> `array[Unit]`
+ `enigma:get_player_and_bot_units_in_sphere(center, radius)` -> `array[Unit]`
+ `enigma:get_level_progress()` -> `number?` (for example, halfway through the level will return 0.5)
+ `enigma:hit_enemy(hit_unit, attacking_player_unit, hit_zone_name, damage_profile, power_multiplier, is_crit, break_shields)` (server only)
+ `enigma:is_enemy_man_sized(unit)` -> `boolean`
+ `enigma:is_peer_local(peer_id)` -> `boolean`
+ `enigma:is_server()` -> `boolean`
+ `enigma:level_key()` -> `string`
+ `enigma:local_peer_id()` -> `string`
+ `enigma:local_player()` -> `table`
+ `enigma:local_player_career_name()` -> `string`
+ `enigma:local_player_unit()` -> `Unit`