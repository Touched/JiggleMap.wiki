All maps have a list of scripts which are run in response to specific events.
You can technically link as many scripts as you like, but only the first of each
type will actually be run.

## Types
There are two main types of map scripts: *standard* and *variable matching*.

### Standard
Standard scripts are single scripts that are run in response to specific events.
They are run unconditionally and should therefore be kept as short as possible
to avoid noticeable lag.

### Variable Matching
Variable matching scripts are actually a list of scripts. Each script in the
list also has a precondition, which is a variable and corresponding value. When
it is time for this type of script to be run, the first script where the
specified variable's value matches the precondition value is run. These types of
scripts are faster than standard map scripts because the condition is checked
outside of the script, which means it doesn't have to be run all the time.

## Events
Each of the above types sub-types which describe when the script is run. There
are seven types of map script.

### `on_map_data_load`
A standard map script. Run just after map data is loaded from the map header.
Allows you to modify some values like changing map tiles.

### `on_match_var_frame`
A variable matching map script. Run every frame it's precondition is matched.
Used to run normal story events (such as the ones in a trigger event).

### `on_map_header_load`
A standard map script. Run just after a new map header is parsed and loaded.
Allows you to override values in the header like light level (flash).

### `on_match_var_init`
A variable matching map script. Run after all other map scripts when a map is
first loaded after a warp. Generally used to modify the player's (or other
NPCs') state.

### `on_map_load`
A standard map script. Run whenever a map is loaded, including after exiting a
menu. Generally used to add special effects to a map via tasks that would be
cleared if the field is unloaded. This includes the bridge swaying effect in
Fortree city.

### `on_dive`
A standard map script. Run whenever the dive script is run. Can be used to
override the target map when diving/resurfacing. This is used only once in the
core games for the [Legendary golems](https://bulbapedia.bulbagarden.net/wiki/Legendary_titans) event.

### `on_return_to_field`
A standard map script. Run only when returning to the field from a menu or
cutscene. Generally used by the game to run an event after a battle.

