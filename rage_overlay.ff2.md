============================
"rage_overlay"
============================

* `rage_overlay` - Temporarily block players' screens with an overlay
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
	* 1. - path to overlay ("root" is \tf\materials\)
	* 2. - duration (def.6)

======
Example
======
```
"ability1"
{
	"name" "rage_overlay"
	"arg1"	"someboss\lol_blockstuff"
	"plugin_name"	"rage_overlay"
}
```
This will cover all non-bosses with `someboss\lol_blockstuff` for 6 seconds when the boss uses its rage. 