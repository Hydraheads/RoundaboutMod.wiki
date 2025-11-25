[Stands](https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Roster) are a central power system within the world of _JoJo's Bizarre Adventure_ and _Roundabout: the JoJo Mod_ that represent the fighting spirit of their users and grant them supernatural abilities. Stands can only be seen by stand-users and their attacks bypass armor and defensive enchantments entirely. 

Within _Roundabout: the JoJo Mod_, stands come in two types: 
* **Main Stands:** Powerful stands with high combat potential and a [Development-based leveling system](https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Mechanics/_edit#development--leveling) (e.g., [Star Platinum](https://github.com/Hydraheads/RoundaboutMod/wiki/Star-Platinum))
* **Secondary Stands:** Stands with fewer abilities and no leveling mechanics, often providing other benefits (e.g., Hey-Ya)

# Obtaining Stands
To obtain a stand, a player must use or shot by a [Stand Arrow](https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Arrow) while having enough experience levels (15 for a Main Stand, no requirement for Secondary Stands).

The stand granted by a Stand Arrow is initially not listed, but pressing Shift+Right-click will allow you to select what kind of stand (Main or Secondary) you would like and roll a random stand within that category. Stand arrows can be rerolled as many times as needed with Shift+Right-click but will cost 1 experience level per reroll.

<p align="center">
<img alt="StandSelect" src="https://github.com/user-attachments/assets/ba74daf9-b789-42db-99e9-833937f53592" height="150"></a>
</p>

## Roadmap

```mermaid
graph LR;
    A("Ancient Meteor") -- Mine --> C["Ancient Meteorite"]
    B["Natural Stand User Mob"] -- Kill --> C
    C -- Smelt --> D["Ancient Meteorite Ingot"]
    D -- Craft --> E["Stand Arrow"]

    click A "https://github.com/Hydraheads/RoundaboutMod/wiki/Ancient-Meteor#ancient-meteor"
    click C "https://github.com/Hydraheads/RoundaboutMod/wiki/Ancient-Meteor#ancient-meteorite"
    click B "https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Mechanics/_edit#stand-user-mobs"
    click D "https://github.com/Hydraheads/RoundaboutMod/wiki/Ancient-Meteor#ancient-meteorite-ingot"
    click E "https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Arrow"
```

# Using Stands

<p align="center">
<img alt="SPAbilities" src="https://github.com/user-attachments/assets/d3f7a510-2c5d-41b2-b827-b35f3d646737" height="120"></a>
</p>

Once obtained, a stand can be summoned and desummoned by pressing "R" by default. While summoned, your stand's abilities will appear in the upper-left corner of the screen. Specific details of your current stand, its moves, and its appearance can be found in the [Power Inventory](https://github.com/Hydraheads/RoundaboutMod/wiki/Power-Inventory-(WIP)).

Upon using a stand Skill, it will be placed on a cooldown of variable length depending on the move used. Cooldown counters are listed in seconds, but standing still and doing nothing will cause cooldowns to accelerate over time, greatly reducing their downtime. 




When a skill has the locked icon (see below), that means the ability is locked and that your stand must gain [Development](https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Mechanics/_edit#development--leveling) to become able to use it. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/d063202b-cc24-4a41-b84f-e4aca1276516" height="50"/>
</p>

## Development & Leveling 
For more, see [Main Page](https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Development-&-Leveling)

A freshly-obtained Main Stand will begin at Development level 1, meaning it will have limited access to its Skills and cosmetic Skins. Using the abilities of a stand will grant EXP that counts towards advancing Development, allowing more Skills and Skins to be unlocked. The Development and level progress of the current stand can be seen from the [Power Inventory](https://github.com/Hydraheads/RoundaboutMod/wiki/Power-Inventory-(WIP)).

# Changing Stands
![StandDisc](https://github.com/user-attachments/assets/1edc43b5-ee57-467c-b340-8fe9fdcc1823)
![StandDiscCraft](https://github.com/user-attachments/assets/c6d7c954-ef48-4d56-9d78-52c168752993)
![StandDiscSP](https://github.com/user-attachments/assets/b3806daf-a759-4fae-a6d0-1e5a324c6cbe)
![StandDiscTW](https://github.com/user-attachments/assets/8b1010f8-bbdb-449e-8092-cbd32b255069)  
The player's current stand can be removed and stored by using a [Stand Disc](https://github.com/Hydraheads/RoundaboutMod/wiki/Stand-Disc). Using a Stand Disc containing a stand can be used to reobtain it, ejecting any stand currently possessed as a disc.

Stand Discs can be thrown into worthy mobs to grant them the contained stand, but this method cannot replace or remove the stand of a stand-user.

# Stand-user Mobs
When a mob spawns, it has a 1/20 chance to be worthy of acquiring a stand from a Stand Arrow and a 1/200 chance to be a natural stand user.

<p align="center">
<img alt="ArrowVibrate" src="https://github.com/user-attachments/assets/96905d70-4b8d-49de-b863-54f22442b448" height="150"></a>
<img alt="StandUserMob" src="https://github.com/user-attachments/assets/59aae1e8-2246-4d0c-8273-0c690ddb851c" height="150"></a>
</p>

Worthy mobs behave normally, but will attract fired Stand Arrows and cause held Stand Arrows to vibrate when nearby. Stand-user mobs have altered behavior, becoming neutral if normally passive and using their stand in ways that vary by the kind of mob.

Natural stand-users of neutral or monster mobs drop at least 1 [Ancient Meteorite](https://github.com/Hydraheads/RoundaboutMod/wiki/Ancient-Meteor#ancient-meteorite) when killed.

## Stand-User Behavior
#### Generic Mobs
Most mobs behave largely as-normal after becoming stand users and will only use generalized attacks or a single special ability. Gravity between stand users causes all stand user mobs to have the slight tendency to occasionally walk towards other stand-users within a range.

#### Creepers
Creepers have unique behavior depending on the stand they possess:
* Star Platinum - Only uses Super Inhale, making it harder for targets to escape their explosion.
* The World - Only uses Time Stop, making them more unpredictable and harder to evade.
* Justice - Uses Illusion Morph to disguise as a pig and approach the player. Repeatedly summons Creeper Corpses if attacked.
* Magician's Red - Only uses Red Bind, allowing them to restrain and disable the (then helpless) player.

#### Villagers
Villagers with stands use the majority of their stands' movesets, will attack Zombies and Pillagers on sight, and have solidarity with other villagers, becoming hostile toward players that attack them. When a stand-user villager reaches 7 health, it will unsummon its stand and become passive, fleeing from zombies and pillagers as normal. A villager damaged into becoming passive will regain their Stand-user behavior once they reach 13 health or more.