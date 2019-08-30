# Easter Abilities

## Abilities

* `model_projectile_replace`
	* 1. Projectile to replace
	* 2. Model to replace projectile with

* `spawn_many_objects_on_kill` and `spawn_many_objects_on_death`
	* 1. Object to spawn
	* 2. Model to use for the object
	* 3. Skin of the model
	* 4. Number of objects to spawn (def. "14")
	* 5. Objects' average distance away from the player (def. "30")

**Note**: `spawn_many_objects_on_kill` spawns objects when the boss kills someone, while `spawn_many_objects_on_death` spawns objects when the *boss* dies.

## Examples
```
"ability1"
{
	"name"			"model_projectile_replace"
	"arg1"			"tf_projectile_pipe"  //Replace grenade models
	"arg2"			"models/player/saxton_hale/w_easteregg.mdl"  //Make the grenade look like an easter egg
	"plugin_name"	"easter_abilities"
}
"ability2"
{
	"name"			"spawn_many_objects_on_kill"
	"arg1"			"tf_ammo_pack"  //Spawn an ammo pack
	"arg2"			"models/player/saxton_hale/w_easteregg.mdl"  //Make the ammo pack look like an easter egg
	"arg3"			"1"  //Ammo pack's skin
	"arg4"			"5"  //Number of ammo packs to spawn
	"arg5"			"30.0"  //Distance away from the player killed to spawn the ammo packs
	"plugin_name"	"easter_abilities"
}
```