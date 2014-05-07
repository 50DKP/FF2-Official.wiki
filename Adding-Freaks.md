Adding Freaks
============================

Its really easy to add a new freak to your Freak Fortress 2 server. 

Navigate to `addons/sourcemod/configs/freak_fortress_2/characters.cfg`. 

It should look something like this: 
```
"Freak Fortress 2"
{
	"1" 	"seeman"
	"2" 	"seeldier"
	"3" 	"demopan"
	"4" 	"ninjaspy"
	"5" 	"gentlespy"
	//Comment the following lines out if you want FF2 bosses only (except the })
	"6"	"saxtonhale"
	"7"	"vagineer_hale"
	"8"	"hhh_hale"
	"9"	"brutal_sniper_hale"
	"10"	"easterbunny"
}

//Uncomment if you want to choose between FF2 and VSH bosses on mapchange
//"Vs Saxton Hale Mode"
//{
//	"1"	"saxtonhale"
//	"2" "vagineer_hale"
//	"3" "hhh_hale"
//	"4" "brutal_sniper_hale"
//	"chances" "1 ; 10 ; 2 ; 2 ; 3 ; 2 ; 4 ; 1"
//}
```

If I want to add Candy Man freak to my server, I have to find out the name of the configuration file, which is `candyman.cfg`.

So I just need to add the `candyman` into the list as well as the incremental integer(11). 

Here's how the new file looks like: 
```
"Freak Fortress 2"
{
	"1" 	"seeman"
	"2" 	"seeldier"
	"3" 	"demopan"
	"4" 	"ninjaspy"
	"5" 	"gentlespy"
	//Comment the following lines out if you want FF2 bosses only (except the })
	"6"	"saxtonhale"
	"7"	"vagineer_hale"
	"8"	"hhh_hale"
	"9"	"brutal_sniper_hale"
	"10"	"easterbunny"
	"11"	"candyman"
}

//Uncomment if you want to choose between FF2 and VSH bosses on mapchange
//"Vs Saxton Hale Mode"
//{
//	"1"	"saxtonhale"
//	"2" "vagineer_hale"
//	"3" "hhh_hale"
//	"4" "brutal_sniper_hale"
//	"chances" "1 ; 10 ; 2 ; 2 ; 3 ; 2 ; 4 ; 1"
//}
```

Now, I just have to wait for the map to change or I can force a level change for this to take effect. 

Enjoy your new freak. 