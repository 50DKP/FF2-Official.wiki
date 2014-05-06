Core Sub Plugins
============================

Freak Fortress 2 comes with several core sub-plugins that can be found under `addons/sourcemod/plugins/freaks`. 

These sub-plugins are: 
* [default_abilities.ff2](https://github.com/50DKP/FF2-Official/wiki/default_abilities.ff2)
* easter_abilities.ff2
* [ff2_1st_set_abilities.ff2](https://github.com/50DKP/FF2-Official/wiki/ff2_1st_set_abilities.ff2)
* [rage_overlay.ff2](https://github.com/50DKP/FF2-Official/wiki/rage_overlay.ff2)
* [special_noanims.ff2](https://github.com/50DKP/FF2-Official/wiki/special_noanims.ff2)

They are activated through the Freak Fortress 2 bosses' abilities which can be found in `addons/sourcemod/configs/freak_fortress_2`. 

One of the example ability would be this: 

	"ability1"
	{
		"name" "charge_bravejump" //executes the function from default_abilities.ff2
		"arg0"	"1" //activation type
		"arg1"	"1.5"
		"arg2"	"5"
		"plugin_name"	"default_abilities" //tells the ability to look into default_abilities.ff2
	}

You would have noticed that there are 5 different things listed here, `name`, `arg0`, `arg1`, `arg2` and `plugin_name`. 

The first one is `plugin_name`(default_abilities). 
`plugin_name`(default_abilities) would be the name of the sub-plugin that is being referenced to. 

The second one is `name`(charge_bravejump). 
`name`(charge_bravejump) is the function that is found inside `plugin_name`(default_abilities). 

For `arg0`, `arg1` and `arg2`, they are different and depends on what arguments the function will accept. 