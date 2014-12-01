============================
"rage_overlay"
============================
* `rage_overlay` - Temporarily block players' screens with an overlay
	* 1. Path to overlay ("root" is /tf/materials/)
	* 2. Duration (def.6)

======
Example
======
```
"ability1"
{
	"name"			"rage_overlay"
	"arg1"			"someboss/lol_blockstuff"
	"plugin_name"	"rage_overlay"
}
```
This will cover all non-bosses with the overlay`/tf/materials/someboss/lol_blockstuff` for 6 seconds when the boss uses its rage. 