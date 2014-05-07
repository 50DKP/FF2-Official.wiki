Sub plugins
============================

Sub plugins are based on Sourcepawn and are hooked by Freak Fortress 2's "events". 

The possible events are as follow: 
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

In order to find out the slot number, we can use `FF2_GetAbilityArgument`.

```
new slot=FF2_GetAbilityArgument(index,this_plugin_name,ability_name,0);
```
But we don't really need to care about the slot number, what really matters is the "function" that is being called. 

```
....
if (!strcmp(ability_name,"rage_uber"))
	Rage_Uber(ability_name,index,slot);
else if (!strcmp(ability_name,"rage_cloneattack"))
	Rage_Cloneattack(ability_name,index);
....
Rage_Uber(const String:ability_name[],index,slot)
{
	//do something
}

Rage_Cloneattack(const String:ability_name[],index)
{
	//do something
}
```


Example
======

```
//Freak Fortress 2
//Template of ability plugin
//DON'T FORGET RENAME COMPILED PLUGIN FROM *.SMX TO *.FF2!!!

#pragma semicolon 1

#include <sourcemod>
#include <sdktools>
#include <sdkhooks>
#include <tf2_stocks>
#include <morecolors>
#include <freak_fortress_2>
#include <freak_fortress_2_subplugin>

#define PLUGIN_VERSION "1.0.0"

public Plugin:myinfo=
{
	name="Very good sub plugin",
	author="You",
	description="FF2: Abilities used by some bosses",
	version=PLUGIN_VERSION,
};

new Handle:OnHaleRage = INVALID_HANDLE;

public APLRes:AskPluginLoad2(Handle:myself, bool:late, String:error[], err_max)
{
	OnHaleRage = CreateGlobalForward("VSH_OnDoRage", ET_Hook, Param_FloatByRef);	
	
	return APLRes_Success;
}


public OnPluginStart2()
{
	LoadTranslations("freak_fortress_2.phrases");
}

public Action:FF2_OnAbility2(client, const String:plugin_name[], const String:ability_name[], status)
{
	new slot=FF2_GetAbilityArgument(client, this_plugin_name, ability_name, 0);
	if(!slot)
	{
		if(!client)
		{
			new Float:distance=FF2_GetRageDist(client, this_plugin_name, ability_name);
			new Float:newDistance=distance;
			new Action:action=Plugin_Continue;

			Call_StartForward(OnHaleRage);
			Call_PushFloatRef(newDistance);
			Call_Finish(action);
			if(action!=Plugin_Continue && action!=Plugin_Changed)
			{
				return Plugin_Continue;
			}
			else if(action==Plugin_Changed)
			{
				distance=newDistance;
			}
		}
	}

	if(!strcmp(ability_name, "rage_speed"))
	{
		new boss=GetClientOfUserId(FF2_GetBossUserId(client));
		
		SetEntDataFloat(boss, FindSendPropInfo("CTFPlayer", "m_flMaxspeed"), 400.0, true);
		TF2_AddCondition(boss, TFCond_SpeedBuffAlly, FF2_GetAbilityArgumentFloat(client, this_plugin_name, ability_name, 1, 5.0));
		TF2_AddCondition(boss, TFCond_HalloweenSpeedBoost, FF2_GetAbilityArgumentFloat(client, this_plugin_name, ability_name, 1, 5.0));
		CreateTimer(FF2_GetAbilityArgumentFloat(client, this_plugin_name, ability_name, 1, 5.0), Timer_StopSpeed, client);
	}
	else if(!strcmp(ability_name, "rage_friendlyfire"))
	{
		ServerCommand("mp_friendlyfire 1");
		CreateTimer(FF2_GetAbilityArgumentFloat(client, this_plugin_name, ability_name, 1, 5.0), Timer_StopFriendlyFire, client);
	}
	else if(!strcmp(ability_name, "rage_stun"))
	{
		Rage_Stun(ability_name, client);
	}
	return Plugin_Continue;
}

public Action:Timer_StopSpeed(Handle:timer, any:client)
{
	SetEntDataFloat(GetClientOfUserId(FF2_GetBossUserId(client)), FindSendPropInfo("CTFPlayer", "m_flMaxspeed"), 280.0, true);
	return Plugin_Continue;
}

public Action:Timer_StopFriendlyFire(Handle:timer, any:client)
{
	ServerCommand("mp_friendlyfire 0");
	return Plugin_Continue;
}

Rage_Stun(const String:ability_name[], client)
{
	decl Float:bossPosition[3];
	decl Float:clientPosition[3];
	new Float:duration=FF2_GetAbilityArgumentFloat(client, this_plugin_name, ability_name, 1, 5.0);
	new boss=GetClientOfUserId(FF2_GetBossUserId(client));
	new Float:distance=FF2_GetRageDist(client, this_plugin_name, ability_name);
	GetEntPropVector(boss, Prop_Send, "m_vecOrigin", bossPosition);
	for(new target=1; target<=MaxClients; target++)
	{
		if(IsClientInGame(target) && IsPlayerAlive(target) && GetClientTeam(target)!=BossTeam)
		{
			GetEntPropVector(target, Prop_Send, "m_vecOrigin", clientPosition);
			if(!TF2_IsPlayerInCondition(target, TFCond_Ubercharged) && (GetVectorDistance(bossPosition, clientPosition)<=distance))
			{
				TF2_StunPlayer(target, duration, 0.0, TF_STUNFLAGS_GHOSTSCARE|TF_STUNFLAG_NOSOUNDOREFFECT, boss);
				CreateTimer(duration, RemoveEntity, EntIndexToEntRef(AttachParticle(target, "yikes_fx", 75.0)));	
			}
		}
	}
}
```