
***FF2 1st Set Abilities***
```
Argument 0 - Ability Slot
	-2 - Invalid slot(will be internally used by FF2 for detecting missing "arg0" argument). Don't use!
	-1 - When Boss loses a life (if he has over 1)
	0 - Rage
	1 - Used by charging brave Jump. Fired every 0.2s
	2 - Demopan's charge of targe, projectiles etc
	3 - Weighdown
	4 - Killed player (not used for sounds)
	5 - Boss killed (not used for sounds)
	6 - Boss backstabbed (not used for sounds)
        7 - Boss market gardened (not used for sounds)
	8..9 - Not used.

Note: Slots 8-9 not implemented. They are NOT called every 0.2s now. Implementation coming soon. Info applies for FF2 1.11.0
```
***Rages***
* `rage_cloneattack` - Seeldier's attack of the clones
	* 1. Clones looks like a boss
	* 2. Clones' attack mode
		* 0. No weapons
		* 1. Weapon as defined in args 6-10
	* 3. Clones' model path (def "")
	* 4. Clones' class number (def "")
	* 5. Clones' ratio (def 0.0)
		* The ratio works as follows:
			* 2.0 - 5 alive, 20 dead = 10 minions (5*2=10)
			* 1.0 - 10 alive, 20 dead = 10 minions (10*1=10)
			* 0.5 - 10 alive, 20 dead = 5 minions (10*0.5=5)
			* 0.3 - 20 alive, 5 dead = 5 minions (20*0.3=6, but can only spawn 5)
			* 0.0 - Respawns all the dead as minions, no matter how many players are alive
	* 6. Clones' weapon classname (def "tf_weapon_bottle")
	* 7. Clones' weapon index (def 191)
	* 8. Clones' weapon attributes (def "68 ; -1")
	* 9. Clones' weapon ammo (def 0)
	* 10. Clones' weapon clip (def 0)
	* 11. Clones' health points (def 0)
	* 12. Will Clones are slayed if their summoner dies? 
		* 0 - Minions aren't slayed if their summoner dies
		* 1 - Minions are slayed if their summoner dies.
* `rage_tradespam` - Demopan's Trade Spam, use rage_overlay for other bosses
* `rage_cbs_bowrage` - CBS's bow rage
* `rage_explosive_dance` - Seeman's Explosive Dance
	* 1. Sound (def "")
* `rage_matrix_attack` - Ninja Spy's slo-mo attack
	* 1. Duration (def 2)-the ability automatically adds one second to whatever you select
	* 2. Timescale (def 0.1)
	* 3. Hidden argument. Usage: unknown (def 0.2)

	
***Special Abilities***

* `special_democharge` - Democharge
* `special_dropprop` - Killed players drops physics prop
	* 1. Model
	* 2. Life duration
	* 3. Remove player's ragdoll
* `special_cbs_multimelee` - Brutal Sniper's multiple melee

***Example***
```
"ability1"
{
	"name" "rage_cloneattack"
	"arg1"	"1"
	"arg2"	"1"
	"arg3" "models/player/wonka.mdl"
	"arg4"	"5"
	"plugin_name"	"ff2_1st_set_abilities"
}
```
This spawns a medic with only a bottle (the default weapon if none is specified) and the model `models/player/wonka.mdl`.