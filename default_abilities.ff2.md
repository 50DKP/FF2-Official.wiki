============================
"default_abilities"
============================
```
Argument 0 - Ability Slot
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
* `rage_uber` - Uber-rage.
	* 1. - Duration (def 5.0)
* `rage_stun` - Stun Rage
	* 1. - Duration (def 5.0)
* `rage_stunsg` - Stun SGs
	* 1. - Duration (def 7.0)
* `rage_preventtaunt` - Do not allow taunt until rage
* `rage_instant_teleport` - Instant teleport to random enemy.

======
Charges (slot 2 or 3)
======

* `charge_bravejump` - Brave Jump
	* 1. - Seconds to charge to 100% (def 1.5)
	* 2. - Seconds to reload (def 5.0)
	* 3. - Force multiplier (ignored for ff2_old_jump 1) (def 1.0)
* `charge_teleport` - Teleport to random enemy.
	* 1. - Seconds to charge to 100% (def 1.5)
	* 2. - Seconds to reload (def 5.0)
	* 3. - Teleporter effect ("")
* `charge_weightdown` - Weightdown

======
Passive Abilities
======
* `special_dissolve` - Dissolves any player killed


======
Examples
======

Example of abilities being used in Freak Fortress 2 boss configurations: 
```
"ability1"
{
	"name"		"rage_uber"		//Ability name
	"arg0"		"0"			//Ability slot
	"arg1"		"10.0"			//Duration of uber
	"plugin_name"	"default_abilities"	//Sub-plugin being called
}
"ability2"
{
	"name"		"charge_weightdown"	//Ability name
	"arg0"		"3"			//Ability slot
	"plugin_name"	"default_abilities"	//Sub-plugin being called
}
```