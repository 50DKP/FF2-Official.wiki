============================
"ff2_1st_set_abilities"
============================
```
*Argument 0 - Ability Slot
	-1 - When Boss lost life (if he has over 1)
	0 - Rage
	1 - Brave Jump
	2 - Demopan's charge of targe, projectiles etc
	3 - Weighdown
	4 - Killed player (not used for sounds)
	5 - Boss killed (not used for sounds)
	6 - Boss backstabbed (not used for sounds)
	7..9 - Not used.
```
======
Rages
======
* `rage_cloneattack` - Seeldier's attack of the clones
	* 1. - clones looks like a boss
	* 2. - clones' attack mode
		* 0. - nothing
		* 1. - weapon as defined in args 6-10
	* 3. - clones' model path (def "")
	* 4. - clones' class number (def "")
	* 5. - clones' ratio (def 0.0)
		* **Clones' ratio** works like this:
			* 1.0 - 10 alive, 20 dead = 10 minions
			* 0.5 - 10 alive, 20 dead = 5 minions
			* 0.5 - 30 alive, 0 dead = 0 minions
			* 0.5 - 20 alive, 10 dead = 10 minions
			* 0.3 - 20 alive, 10 dead = 3 minions
			* 0.3 - 20 alive, 5 dead = 5 minions
			* 0.0 - 20 alive, 10 dead = 10 minions
			* 0.0 - 10 alive, 20 dead = 20 minions
			* 0.0 - 2 alive, 28 dead = 28 minions
	* 6. - clones' weapon classname (def "tf_weapon_bottle")
	* 7. - clones' weapon index (def 191)
	* 8. - clones' weapon attributes (def "68 ; -1")
	* 9. - clones' weapon ammo (def 0)
	* 10. - clones' weapon clip (def 0)
	* 11. - clones' health points (def 0)
* `rage_tradespam` - Demopan's Trade Spam, use rage_overlay for other bosses
* `rage_cbs_bowrage` - CBS's bow rage
* `rage_explosive_dance` - Seeman's Explosive Dance
	* 1. - sound (def "")
* `rage_matrix_attack` - Ninja Spy's slo-mo attack
	* 1. - sound
	* 2. - model of rocket
	
======
Special Abilities
======

* `special_democharge` - DemoCharge
* `special_dropprop` - Killed players drops physics prop
	* 1. - model
	* 2. - life duration
	* 3. - remove player's ragdoll
* `special_cbs_multimelee` - Brutal Sniper's multiple melee

======
Example
======
```
"ability1"
{
	"name" "rage_cloneattack"
	"arg1"	"1"
	"arg2"	"1"
	"arg3" "models\player\wonka.mdl"
	"arg4"	"5"
	"plugin_name"	"ff2_1st_set_abilities"
}
```
This spawns a medic with melee weapon only and has the model `models\player\wonka.mdl`.