Soft & Wet is a mixed melee and medium-ranged Main Stand that creates bubbles to attack and achieve various tasks.

<img src="https://github.com/user-attachments/assets/de923037-1acc-4919-a484-7e60a204f646" height="320"/>

# Stand Abilities
## Skills
### Punch
Throws a stand punch. If held or pressed repeatedly, a combo of up to 3 punches can be performed with the final hit having boosted damage, knockback, and guard-breaking. The punch cooldown is increased if the third punch is thrown. 

### Guard
Positions the stand in front of you to protect you like a shield. Can be temporarily disabled by guard-breaking attacks or after absorbing enough damage. Guard meter replaces EXP bar while active.

### Heavy Kick / Encasement Strike
Holding and releasing causes Soft & Wet to perform a strong kick attack with high knockback. When fully charged, performs a weaker punch that encases the target in a bubble, causing them to float upward.

### Barrage of Punches
Briefly winds up before performing a flurry of punches that concludes with a strong punch with high knockback and guard-break. Multiple targets can be caught in a rush at once and will be unable to move or make actions. Physical projectiles struck by a stand rush are deflected. While charging and performing a rush, speed is reduced and taking (non-tick) damage will cancel the process. Barrages can also be cancelled by releasing block, allowing for a shorter cooldown. Barraging a target that is charging or performing a barrage will cause a clash, initiating a timing challenge (similar to horse-jumping) to determine which user deals damage.

### Barrage of Bubbles
Soft & Wet performs a flurry of non-damaging punches, burying 4 explosive bubbles in the ground that will spring out at recent attack targets within range.

### Plunder Selection
Opens a menu where the plunder type of subsequent bubbles can be set. There are 8 plunder types:

* Items - Bubbles pick up items and bring them back to the user.
* Sound - Creates silent zones or silences mobs on hit. Stolen sounds are released when the bubble pops.
* Sight - Bubble temporarily blinds the target on impact.
* Oxygen - Steals oxygen and brings it to the user. Can steal air from the surface of water or from lungs of underwater mobs to make them drown.
* Friction - Bubble steals the friction from blocks, making them slippery, or from mobs, making them slip on all surfaces.
* Mobs - Small mobs struck will be caught in the bubble and brought to the user, allowing easy transport.
* Moisture - Bubbles can pick up and transport Water, Lava, Gasoline, or blood, allowing them to be placed in a new location or used on mobs.
* Effects - Bubble steals status effects from struck targets. Stolen effects can be passed to another mob by hitting them with the bubble or claimed by the player by punching it (not using stand).

### Plunder Bubble
Soft & Wet fires a single bubble that takes things away on impact according to the plunder type selected by the Plunder Selection skill.

### Bubble Spread
Rapidly scatters 12 plunder bubbles around the user. While the spread exists, retriggering the skill will pop the spread.

### Bubble Redirect
Causes all plunder bubbles that have taken something to move toward the block or entity faced.

### Bubble Spread Redirect
Causes all plunder bubbles generated from the Bubble Spread ability that have not yet taken something to move toward the block or entity faced.

### Bubble Pop
Causes all current bubbles to pop. Popped explosive bubbles will cause AOE knockback.

### Item Launching Bubble
Creates an explosive bubble containing the player's held item. The bubble pops on contact, dealing damage and dropping the held item. If manually popped using the Bubble Pop ability, the explosive bubble launches the contained item, dealing varying damage based on what was launched. Blocks launched this way will be placed on impact with a surface, allowing it to be used for building. 

### Dash
Press C to dash, gaining a burst of speed in a single direction. If you time it well with a jump, you gain additional distance at the cost of a longer cooldown. Shares a cooldown with stand leap.

### Fall Brace
Soft & Wet creates bubbles and uses its body to reduce the impact of a fall. Long falls will still deal fall damage, but the amount will be reduced.

### Vault
Pressing C while in the air and facing a ledge lets you grab the ledge with your stand, launching you above it. This is useful for climbing trees or making risky jumps.

### Bubble Scaffolding
Creates a chain of up to 10 bubble scaffolds in the direction faced by the player, allowing them to be shaped as they are placed. Bubble scaffolds can be climbed and stood on like standard scaffold blocks, but ignore gravity and pop 10 seconds after being created. Fall damage is greatly reduced if landing on a bubble scaffold.

### Encasement Bubble
Creates a large bubble that players can enter by right-clicking. While encased, players can hold jump to jump higher, take no fall damage, drown half as fast, walk on powdered snow without sinking, and are immune to the effects of air pressure attacks. The bubble pops upon taking damage or attacking with a sharp item (Sword, Axe, Pickaxe, Glaive, Knife, Shears, etc.). If a mob walks into an encasement bubble, it will go inside, gaining its effects. Shears can be used to harmlessly remove a bubble from a mob.

### Toggle Shooting Mode
Toggles shooting mode, a state where the player cannot use held items, but gains the ability to fire explosive bubbles when attacking. Explosive Bubbles deal damage on contact, have moderate knockback when detonating, and can break Glass, Leaves, and Ice. While in shooting mode, two bars replace the EXP bar: 

* Cooldown Bar (Bottom) - Fills by 25% per bubble fired and decreases quickly. Prevents bubbles from being fired while above 75%
* Explosive Spin Meter (Top) -  Fills by 1/12 per bubble fired and decreases slowly. activates Explosive Spin Mode when filled.

While in Explosive Spin Mode, bubbles can be fired at high speed with no cooldown gain and the Go Beyond skill can be used once, instantly ending explosive spin. Explosive Spin Mode lasts for 5 seconds. 

### Go Beyond
While Explosive Spin Mode is active, hovering over a mob will highlight them. Activating Go Beyond fires a slow-moving, homing, invisible bubble that deals very high damage and knockback on contact with the highlighted target, phasing through blocks and other mobs on the way. Go Beyond bubbles will detonate 15 seconds after being fired if they fail to reach their target. Firing a Go Beyond bubble instantly ends Explosive Spin Mode, regardless of remaining time.

### Water Shield
Empties a held water bottle to briefly shield against projectiles and extinguish yourself if on fire. Any projectiles blocked will be held in explosive bubbles, allowing them to be launched back by popping the bubbles. 

# Stand Development and Unlocks
## Stand EXP Sources
<table style="width:50%">
	<tr>
		<b>
		<th>
		  Ability Name:
		</th>
		<th>
		  Icon:
		</th>
		<th>
		  Experience Value:
		</th>
		</b>
	</tr>
	<tr>
		<td>
			Stand Mining
		</td>
		<td>
			N/A
		</td>
		<td>
			1 (38% chance)
		</td>
	</tr>
	<tr>
		<td>
			Punch
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#punch"><img alt="Punch" src="https://github.com/user-attachments/assets/9f0ae1ab-6104-4f40-815b-eb6c377272d4" height="50"></a>
		</td>
		<td>
			1 (Normal Hit), 2 (Final combo hit) 
		</td>
	</tr>
	<tr>
		<td>
			Heavy Kick / Encasement Strike
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#heavy-kick--encasement-strike"><img alt="Encasement Strike" src="https://github.com/user-attachments/assets/77f8164b-2898-415f-a2c8-1373fdd99993" height="50"></a>
		</td>
		<td>
			1 (Heavy Kick), 5 (Encasement Strike)
		</td>
	</tr>
	<tr>
		<td>
		Barrage of Punches
		</td>
		<td>
		  <a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#barrage-of-punches"><img alt="PunchBarrage" src="https://github.com/user-attachments/assets/8bbc0fba-71bf-418a-a846-a48944663484" height="50"></a>
		</td>
		<td>
		  8 (Last Hit)
		</td>
	</tr>
	<tr>
		<td>
			Explosive Bubble
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#toggle-shooting-mode"><img alt="ExplosiveBubble" src="https://github.com/user-attachments/assets/922d39b2-c6a1-4d3f-99dd-8c735c016a70" height="50"></a>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#barrage-of-bubbles"><img alt="BubbleBarrage" src="https://github.com/user-attachments/assets/e21033cc-142a-4d61-830f-c2311dc0ad8f" height="50"></a>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#item-launching-bubble"><img alt="ItemBubble" src="https://github.com/user-attachments/assets/eb3b6ad4-fc85-415e-825b-c938bdef7a89" height="50"></a>
		</td>
		<td>
			1
		</td>
	</tr>
	<tr>
		<td>
		Encasement Bubble
		</td>
		<td>
		  <a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#encasement-bubble"><img alt="EncasementBubble" src="https://github.com/user-attachments/assets/f7d82568-8cb2-4aeb-ac82-7cb1d98e7b28" height="50"></a>
		</td>
		<td>
		  1
		</td>
	</tr>
	<tr>
		<td>
		Bubble Scaffold
		</td>
		<td>
		  <a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#bubble-scaffolding"><img alt="BubbleScaffold" src="https://github.com/user-attachments/assets/78b85544-02e7-4e62-95ef-5b19fb78a237" height="50"></a>
		</td>
		<td>
		  1
		</td>
	</tr>
	<tr>
		<td>
			Dash
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#dash"><img alt="Dash" src="https://github.com/user-attachments/assets/f7e1a21f-d9a2-40ea-bd17-63d4185a8431" height="50"></a>
		</td>
		<td>
			1 (20% chance)
		</td>
	</tr>
	<tr>
		<td>
			Vault
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Soft-&-Wet#vault"><img alt="Vault" src="https://github.com/user-attachments/assets/08ae0388-ee12-45a3-a39b-a6bc0b947a80" height="50"></a>
		</td>
		<td>
			1 (15% chance)
		</td>
	</tr>
</table>

## Development Unlocks
<table style="width:50%">
	<tr>
		<b>
		<th rowspan="2">
		  Development<br>
		  Level:
		</th>
		<th colspan="2">
		  EXP Required:
		</th>
		<th colspan="2">
		  Unlocks:
		</th>
		</b>
	</tr>
	<tr>
		<th>
		  Level:
		</th>
		<th>
		  Cumulative:
		</th>
		<th>
		  Skins:
		</th>
		<th>
		  Skills:
		</th>
	</tr>
	<tr>
		<td>
			1
		</td>
		<td>
			0
		</td>
		<td>
			0
		</td>
		<td>
			N/A
		</td>
		<td>
			N/A
		</td>
	</tr>
	<tr>
		<td>
			2
		</td>
		<td>
			100
		</td>
		<td>
			100
		</td>
		<td>
			Manga
		</td>
		<td>
			Bubble Spread, Bubble Spread Redirect
		</td>
	</tr>
	<tr>
		<td>
			3
		</td>
		<td>
			155
		</td>
		<td>
			255
		</td>
		<td>
			Debut
		</td>
		<td>
			Bubble Scaffolding
		</td>
	</tr>
	<tr>
		<td>
			4
		</td>
		<td>
			210
		</td>
		<td>
			465
		</td>
		<td>
			Striped, Colors
		</td>
		<td>
			Toggle Shooting Mode, Barrage of Bubbles
		</td>
	</tr>
	<tr>
		<td>
			5
		</td>
		<td>
			265
		</td>
		<td>
			730
		</td>
		<td>
			Figure
		</td>
		<td>
			Item Launching Bubble
		</td>
	</tr>
	<tr>
		<td>
			6
		</td>
		<td>
			320
		</td>
		<td>
			1050
		</td>
		<td>
			Sunken, Sunken G
		</td>
		<td>
			Water Shield
		</td>
	</tr>
	<tr>
		<td>
			7
		</td>
		<td>
			375
		</td>
		<td>
			1425
		</td>
		<td>
			The King, Beta
		</td>
		<td>
			Go Beyond
		</td>
	</tr>
	<tr>
		<td>
			Secret
		</td>
		<td colspan="2">
			Conditional*
		</td>
		<td>
			Kira
		</td>
		<td>
			None
		</td>
	</tr>
</table>
*Eat a <a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Locacaca-&-New-Locacaca#new-locacaca">New Locacaca</a> near a cat.