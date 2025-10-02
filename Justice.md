Justice is a mixed melee and long-ranged support Main Stand that uses fog to create illusions, puppeteer bodies, and enhance physical attacks.

<img src="https://github.com/user-attachments/assets/cb26e11b-4388-4854-85e3-59032a72f38e" height="320"/>

# Stand Abilities
## Passive Abilities
### Fog Enhancement
Increases mining and melee attack speed while Justice is summoned.

### Corpse Army
When a Zombie, Skeleton, Creeper, Spider, or Villager (including Witches and all illagers) is killed using an [Executioner Axe](https://github.com/Hydraheads/RoundaboutMod/wiki/Executioner-Axe) or [Scissors](https://github.com/Hydraheads/RoundaboutMod/wiki/Scissors) (Justice-user only), a body is dropped that can be risen immediately or stored in a [Body Bag](https://github.com/Hydraheads/RoundaboutMod/wiki/Body-Bag). If the user activates a fog field, up to 12 nearby bodies will become puppets for the user to control and will be unable to return to a Body Bag. Risen spiders can be mounted and controlled.

## Skills
### Fog Field
Creates a field of fog spanning 100 blocks in each direction centered on the user. Within the fog, illusion blocks become visible, corpses on the ground will stand to await orders, and visibility will drop considerably for non-Justice users.

### Fog Chains
Pulls any [bleeding](https://github.com/Hydraheads/RoundaboutMod/wiki/Potion-Effects#bleed) entities within your fog in the direction the player is looking. Can be used to reposition enemies to create distance, prevent fleeing, or otherwise fling them into traps or swarms of enemies.

### Illusion Morph
* Player - Dispels any current illusion morph, returning the player to their standard appearance.
* Villager - Grants a reputation trade discount that stacks with Hero of the Village and makes Iron Golems passive toward you. Will give the player Enya's OVA disguise if using the "OVA" skin and a Herobrine disguise if using the "Stray" skin.
* Zombie - Zombies become neutral, Villagers will flee from the player, and Iron Golems become hostile.
* Skeleton - Skeletons become neutral and Iron Golems/Wolves become hostile. Disguises as a Stray with the "Stray" skin and a Wither Skeleton while using the "Wither" skin.

### Illusion Blocks
Opens a menu similar to the creative mode inventory that allows the player to obtain infinite Foggy Blocks and Foggy Coatings. Foggy-type blocks are only visible in fog and are intangible. While visible, mobs will pathfind around foggy blocks as if they were standard blocks.

### Dash
Press C to dash, gaining a burst of speed in a single direction. If you time it well with a jump, you gain additional distance at the cost of a longer cooldown. Shares a cooldown with stand leap.

### Justice Control
Allows the player to take control of Justice and fly freely within a large range. Justice has no direct attacks, but can quickly scout and issue tactical commands to control risen corpses.

### Tactics Menu
**Management Tactics:**
* Team Color - Changes the appearance of all raised corpses to discern ownership in group battles. Options include default, red, blue, and green.
* Cackle - A taunting laugh. No direct combat usage.
* Select All - Selects all corpses obedient to the player.
* Deselect All - Deselects all selected corpses.
* Destroy Corpses - Kills all selected corpses. Can be used to quickly clean up after fights or to free slots to raise new corpses.

**Movement Tactics:**
* Follow - Causes selected corpse(s) to follow the user.
* Stay Put - Causes selected corpse(s) to stand in place.
* Roam - Causes selected corpse(s) to randomly roam in the area around their current position.

**Battle Tactics:**
* Defend - Causes selected corpse(s) to attack anything that damages the user.
* Hunt Monsters - Causes selected corpse(s) to attack monsters on sight.
* Hunt Target - Causes selected corpse(s) to only attack if ordered to.
* Hunt Players - Causes selected corpse(s) to attack players on sight.
* Stand Down - Causes selected corpse(s) to stop fighting.

### Illusion Clones
Dispels the current illusion morph and creates 2 clones of the user that walk forward 45° to the player's left and right for 5 seconds before disappearing. If a clone is attacked, it will be instantly destroyed. If the player is attacked while a clone exists, they will switch places and the clone will be destroyed in their place, preventing damage.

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
			Dealing Damage (Any Player Attack)
		</td>
		<td>
			N/A
		</td>
		<td>
			1
		</td>
	</tr>
	<tr>
		<td>
			Mining (With Stand Summoned)
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Justice#fog-enhancement"><img alt="FogEnhancement" src="https://github.com/user-attachments/assets/83b76151-f4d6-4e50-8cbe-bab95bf05c08" height="50"></a>
		</td>
		<td>
			1 (38% chance)
		</td>
	</tr>
	<tr>
		<td>
			Fog Chains
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Justice#fog-chains"><img alt="FogPull" src="https://github.com/user-attachments/assets/5ca10f46-5772-4f5d-8957-f232e526c3d0" height="50"></a>
		</td>
		<td>
			4
		</td>
	</tr>
	<tr>
		<td>
		Dealing Damage (Corpse)
		</td>
		<td>
		  <a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Justice#corpse-army"><img alt="Corpses" src="https://github.com/user-attachments/assets/6c7fe92c-1127-46be-9660-990940ffeb91" height="50"></a>
		</td>
		<td>
		  1
		</td>
	<tr>
		<td>
			Dash
		</td>
		<td>
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Justice#dash"><img alt="Dash" src="https://github.com/user-attachments/assets/ca3327cf-ef85-4efa-80dd-d0d9cc1b362d" height="50"></a>
		</td>
		<td>
			1 (20% chance)
		</td>
	</tr>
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
			50
		</td>
		<td>
			50
		</td>
		<td>
			Manga, OVA 
		</td>
		<td>
			Illusion Morph (Villager)
		</td>
	</tr>
	<tr>
		<td>
			3
		</td>
		<td>
			150
		</td>
		<td>
			200
		</td>
		<td>
			Stray, Bogged
		</td>
		<td>
			Illusion Morph (Zombie)
		</td>
	</tr>
	<tr>
		<td>
			4
		</td>
		<td>
			300
		</td>
		<td>
			500
		</td>
		<td>
			Wither, Twilight, JoJonium
		</td>
		<td>
			Illusion Morph (Skeleton)
		</td>
	</tr>
	<tr>
		<td>
			5
		</td>
		<td>
			400
		</td>
		<td>
			900
		</td>
		<td>
			Tarot, Pirate, Dark Mirage
		</td>
		<td>
			Illusion Clones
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
			Flame, Blue Flame
		</td>
		<td>
			None
		</td>
	</tr>
</table>
*Travel to a Basalt Delta biome in the Nether and summon Justice.