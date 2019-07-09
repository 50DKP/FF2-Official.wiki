============================
Default Abilities
============================
Rages
======
* `rage_uber` - Uber
	* 1. Duration (def 5.0)
* `rage_stun` - Stun players
	* 1. Duration (def 5.0)
* `rage_stunsg` - Stun sentry guns
	* 1. Duration (def 7.0)
* `rage_instant_teleport` - Instantly teleport to a random enemy

======
Charges (slot 2 or 3)
======

* `charge_bravejump` - Brave Jump
	* 1. Seconds to charge to 100% (def 1.5)
	* 2. Seconds to reload (def 5.0)
	* 3. Force multiplier (ignored for ff2_old_jump 1) (def 1.0)
* `charge_teleport` - Teleport to random enemy.
	* 1. Seconds to charge to 100% (def 1.5)
	* 2. Seconds to reload (def 5.0)
	* 3. Teleporter effect ("")
* `charge_weightdown` - Weighdown

======
Passive Abilities
======
* `special_dissolve` - Dissolves any player killed


======
Examples
======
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