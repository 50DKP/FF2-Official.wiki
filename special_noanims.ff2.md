============================
"special_noanims"
============================

* `special_noanims` - Disable animations of Boss's model
	* 1. - Custom Model Rotates (def.0)
	
* `rage_new_weapon` - Boss gets a weapon. Like a CBS' bow rage, but you set a weapon
	* 0. - slot of ability (def.0)
		* -1. - When Boss lost life (if he has over 1)
		* 0. - Rage
		* 1. - Brave Jump
		* 2. - Demopan's charge of targe, projectiles etc
		* 3. - Weighdown
		* 4. - Killed player (not used for sounds)
		* 5. - Boss killed (not used for sounds)
		* 6. - Boss backstabbed (not used for sounds)
		* 7..9 - Not used.
	* 1. - weapon's classname
	* 2. - weapon's item definition index
	* 3. - weapon's attributes (Format is "attribute ; value ; attribute2 ; value2")
	* 4. - weapon's slot
		* 0. - primary
		* 1. - secondary / Sapper
		* 2. - melee
		* 3. - Construction PDA (Engineer) / Disguise Kit (Spy)
		* 4. - Destruction PDA (Engineer) / Watches (Spy)
		* 5. - Builder (Engineer, required to make Construction PDA/Destruction PDA work)
	* 5. - weapon's ammo
	* 6. - force switch to this weapon (0/1)
	* 7. - weapon's clip

======
Example
======

There are some significant difference between these 2 examples, please take a close look at `arg5` and `arg7`.  `arg5` makes the boss "reload" his weapon before being able to shoot, while `arg7` allows the boss to use the weapon immediately.  Use `arg7` for clipless weapons (minigun, flamethrower, etc).
```
"ability1"
{
	"name" "rage_new_weapon"
	"arg1"	"tf_weapon_revolver"
	"arg2"	"161"
	"arg3"	"2 ; 9 ; 6 ; 0.5 ; 266 ; 99 ; 150 ; 1 ; 25 ; 0 ; 106 ; 0"
	"arg4"	"0"
	"arg5"	"6" //weapon ammo should be used for this type of weapon
	"arg6"	"1"
	"plugin_name"	"special_noanims"
}
```

This gives the hale a 161 index pistol (big kill) with 6 ammunition and the `arg3` attributes when rage is used. 
```
"ability1"
{
	"name" "rage_new_weapon"
	"arg1" "tf_weapon_minigun"
	"arg2" "15"
	"arg3" "1 ; 0.75 ; 15 ; 1 ; 32 ; 1 ; 266 ; 99" //1 is damage penalty, 15 is no random crits, 149 is bleeding duration, 32 is slow enemy on hit, 266 is pentration
	"arg4" "0"
	"arg6" "1"
	"arg7" "50" //weapon clip should be used for this type of weapon
	"plugin_name" "special_noanims"
}
```
This gives the hale a 15 index minigun (Minigun) with 50 ammunition and the `arg3` attributes when rage is used. 