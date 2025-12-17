Ratt is a long-ranged Main Stand that fires needles that [melt](https://github.com/Hydraheads/RoundaboutMod/wiki/Potion-Effects#melting) their targets on impact, reducing their maximum HP with each hit.

<img src="https://github.com/user-attachments/assets/edb8b3ff-9f4f-47c9-bf6a-c797c2267473" height="320"/>

# Stand Abilities
## Passive Abilities
### Flesh Blocks/Chunks
Mobs that die while inflicted with [Melting](https://github.com/Hydraheads/RoundaboutMod/wiki/Potion-Effects#melting) will drop a flesh projectile that creates [Flesh Block](https://github.com/Hydraheads/RoundaboutMod/wiki/Flesh-(Flesh-Chunk,-Flesh-Block,-and-Bucket-of-Melted-Flesh)#flesh-block) tiles on the ground worth 5 flesh. Flesh Blocks are slow to break and slow the movement of mobs and players traveling through them. Ratt users have total immunity to the movement penalties of Flesh Blocks and can right-click Flesh Blocks with an empty hand to instantly obtain their value in [Flesh Chunks](https://github.com/Hydraheads/RoundaboutMod/wiki/Flesh-(Flesh-Chunk,-Flesh-Block,-and-Bucket-of-Melted-Flesh)#flesh-chunk), food items that are significantly better for Ratt users.

### Flesh Bucket
Right-clicking on [Flesh Blocks](https://github.com/Hydraheads/RoundaboutMod/wiki/Flesh-(Flesh-Chunk,-Flesh-Block,-and-Bucket-of-Melted-Flesh)#flesh-block) with a Bucket will fill it with up to 16 flesh obtained from a 5×5 block area centered around the point clicked. Right-clicking while holding a [Bucket of Melted Flesh](https://github.com/Hydraheads/RoundaboutMod/wiki/Flesh-(Flesh-Chunk,-Flesh-Block,-and-Bucket-of-Melted-Flesh)#bucket-of-melted-flesh) will fire a flesh projectile that places its value in Flesh Blocks on impact with the ground, allowing Flesh Blocks to be quickly cleaned or spread. Any entities struck by the flesh projectile will be inflicted with Slowness II for 3 seconds. All players are capable of doing this, so this passive skill is just to give information.

## Skills
### Scoped Mode
When activated, Ratt will be held in the user's hand, providing a moderate visual zoom and replacing the ability to attack or use items. While in this state, a meter will appear over the cursor, and the "Mode Change" and "Fire Darts" skills become usable.

### Mode Change
When activated, toggles the firing mode between Burst Fire and Single Fire. 

#### Burst Fire
Shoots up to three darts, gaining one dart for each third of the meter charged, allowing for multiple stacks of Melting to be applied quickly. Melting applied by Burst Fire darts lasts for 30 seconds.

#### Single Fire
Shoots a single dart that can be fired as early as the one-third charge but has significantly increased knockback, damage, and a Melting duration of 45 seconds when fully-charged.

### Fire Darts
Holding right-click will cause the meter above the cursor to fill, allowing darts to be fired by left-clicking upon reaching at least a third, but with increased effects at higher levels. All darts inflict the Melting effect on hit, a stacking effect that reduces the maximum HP of the target by 1 per level. Darts fired from Scoped Mode can ricochet once upon hitting a block.

### Ratt Place
Allows Ratt to be placed as a stationary turret at a distance of up to ~8 blocks at the position of the cursor. If the player is looking at the side or bottom of a block, or the side of the block beneath it, Ratt will be placed on top of the block. While placed, Ratt will aim at the cursor, and outlines will appear around entities you face within range, locking Ratt's aim onto them. While Ratt is placed, crouching will highlight Ratt and replace the EXP bar with a bar displaying its distance from you. The user must remain within 30 blocks of Ratt at all times or it will return to their shoulder. In addition to range limitations, stand users can use their stands or melee attacks to attack Ratt directly while it is placed, dealing damage to the user and returning it to their shoulder.

### Placed Burst Fire
While Ratt is placed, this move can be activated, firing a tight cluster of 3 Ratt Darts that apply Melting for 30 seconds. Unlike the Scoped Mode burst fire skill, the darts are fired simultaneously and do not ricochet.

### Automatic Mode
Can be activated when Ratt is placed on the ground and a target is highlighted. Upon activation, Ratt's aim will lock onto the specified target and take repeated burst fire shots as quickly as possible. Automatic Mode can be cancelled by retriggering the ability, picking up Ratt, or unsummoning the stand entirely.

### Dash
Press C to dash, gaining a burst of speed in a single direction. If you time it well with a jump, you gain additional distance at the cost of a longer cooldown.

### Ratt Leap
Launches Ratt in the direction faced by the cursor. Lateral launches do not travel far, but Ratt can leap ~10 blocks vertically, making it most effective for repositioning to high ground or reaching a better spot from which to shoot a target.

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
			Fire Darts*
		</td>
		<td>
			<a href=""><img alt="ScopedMode" src="https://github.com/user-attachments/assets/bff927cb-8634-4bd6-9ca4-b510b269ac7b" height="50"></a><a href=""><img alt="FireDarts" src="https://github.com/user-attachments/assets/69528ae9-0f8e-4d06-909e-f5a06a8be651" height="50"></a>
		</td>
		<td>
			2 (per mob hit)
		</td>
	</tr>
	<tr>
		<td>
			Placed Burst Fire*
		</td>
		<td>
			<a href=""><img alt="RattPlace" src="https://github.com/user-attachments/assets/7a5da955-c93e-4457-bdd7-874681944e8d" height="50"></a><a href=""><img alt="PlacedBurstFire" src="https://github.com/user-attachments/assets/1525d143-db32-4923-aebd-5867a67e9718" height="50"></a>
		</td>
		<td>
			2 (per mob hit)
		</td>
	</tr>
	<tr>
		<td>
			Dash
		</td>
		<td align="center">
			<a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Magician's-Red#dash"><img alt="Dash" src="https://github.com/user-attachments/assets/ca3327cf-ef85-4efa-80dd-d0d9cc1b362d" height="50"></a>
		</td>
		<td>
			1 (20% chance)
		</td>
	</tr>
</table>
*EXP is granted per hit, meaning that Burst Fire attacks will grant EXP 3 times.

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
			Melon, Aztec, Cavern
		</td>
		<td>
			Scoped Mode, Burst Fire
		</td>
	</tr>
	<tr>
		<td>
			3
		</td>
		<td>
			100
		</td>
		<td>
			200
		</td>
		<td>
			Guardian, E. Guardian, Redd
		</td>
		<td>
			Single Fire
		</td>
	</tr>
	<tr>
		<td>
			4
		</td>
		<td>
			100
		</td>
		<td>
			300
		</td>
		<td>
			Sand, Snowy, Nether
		</td>
		<td>
			Ratt Leap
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
			Rat?, The King, Cyborg Rat
		</td>
		<td>
			None
		</td>
	</tr>
</table>
*Kill a living entity (mob/player) with Ratt while it is on a <a href="https://github.com/Hydraheads/RoundaboutMod/wiki/Wooden-Manor-Chair">Wooden Manor Chair</a>.