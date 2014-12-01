============================
"special_noanims"
============================

* `special_noanims` - Disable animations of Boss's model
	* 1. Custom Model Rotates (def. 0)
* `rage_new_weapon` - Boss gets a custom weapon
	* 0. Slot of ability (def. 0)
	* 1. Weapon's classname
	* 2. Weapon's item definition index
	* 3. Weapon's attributes (Format is "attribute ; value ; attribute2 ; value2")
	* 4. Weapon's slot
		* 0. Primary
		* 1. Secondary
		* 2. Melee
		* 3. Construction PDA (Engineer) / Disguise Kit (Spy)
		* 4. Destruction PDA (Engineer) / Watches (Spy)
		* 5. Builder (Engineer, required to make Construction PDA/Destruction PDA work)
	* 5. Weapon's ammo
	* 6. Force switch to this weapon (0/1)
	* 7. Weapon's clip

======
Examples
======
There are some significant differences between these 2 examples-take a close look at `arg5` and `arg7`.  `arg5` makes the boss "reload" his weapon before being able to shoot, while `arg7` allows the boss to use the weapon immediately.  Use `arg7` for clipless weapons (minigun, flamethrower, etc).  However, `arg5` must also be set to **at least** 1 for clipless weapons to operate.
```
"ability1"
{
	"name"			"rage_new_weapon"
	"arg1"			"tf_weapon_revolver"
	"arg2"			"161"
	"arg3"			"2 ; 9 ; 6 ; 0.5 ; 266 ; 99 ; 150 ; 1 ; 25 ; 0 ; 106 ; 0"
	"arg4"			"0"
	"arg5"			"6" //weapon ammo should be used for this type of weapon
	"arg6"			"1"
	"plugin_name"	"special_noanims"
}
```
This gives the boss a Big Kill with 6 ammo and the `arg3` attributes when rage is used. 

```
"ability1"
{
	"name"		"rage_new_weapon"
	"arg1"		"tf_weapon_minigun"
	"arg2"		"15"
	"arg3"		"1 ; 0.75 ; 15 ; 1 ; 32 ; 1 ; 266 ; 99" //1 is damage penalty, 15 is no random crits, 149 is bleeding duration, 32 is slow enemy on hit, 266 is penetrate multiple enemies
	"arg4"		"0"
	"arg5"		"1"
	"arg6"		"1"
	"arg7"			"50" //weapon clip should be used for this type of weapon
	"plugin_name"	"special_noanims"
}
```
This gives the hale a Minigun with 50 clip and the `arg3` attributes when rage is used. 