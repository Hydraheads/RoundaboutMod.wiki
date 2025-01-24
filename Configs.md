Roundabout uses its own config system and does not rely on dependencies to operate. Roundabout config files can be found within the "config" folder of the Curseforge instance and within server files. The instance of Minecraft must restart before changed configs take effect.

# Client Configs
(Found in "roundabout-clientOnly.json")
* **only_stand_users_can_see_stands:** true by default, makes stands invisible to non-stand users.
* **only_stand_users_can_see_vanilla_ghost_mobs:** false by default, makes ghasts, phantoms, etc. invisible to non-stand users.
* **render_justice_hands_while_piloting:** true by default, makes Justice's hands visible to the player in pilot mode.
* **render_gas_splatter_overlay:** false by default, causes a screen overlay to appear when doused in gasoline.
* **show_creative_text_on_worthiness_arrow:** true by default, displays an item lore description on Worthiness Arrows.

Particle Settings:
* **render_justice_particles_in_first_person:** true by default, determines if Justice produces fog while in 1st person.
* **render_justice_particles_while_piloting_in_first_person:** false by default, determines if Justice produces fog while piloting in 1st person.
* **justice_fog_particles_per_tick:** 5 by default, determines the number of fog particles produced by Justice.
* **justice_skin_flame_particles_per_tick:** 3 by default, determines the number of flame particles when using the "Flame" and "Blue Flame" Justice skins.
* **body_bag_holding_particles_per_five_ticks:** 1 by default, determines the number of particles emitted from corpses while holding a body bag.

Opacity Settings: (Values range from 0-100)
* **opacity_of_stand:** 100.0 by default, determines how opaque your own stand is to yourself. Has no effect for other players' visibility.
* **opacity_while_attacking:** 100.0 by default, determines opacity of stand while performing an attack animation.
* **opacity_of_others:** 100.0 by default, determines how opaque the stands of other players/mobs appear to you. 

Time Stop Settings:
* **time_stop_freezes_screen:** false by default, freezes the screen of time-stopped players to match canon perspective.
* **simple_time_stop_shader:** true by default, adds a desaturation shader over your vision when time is stopped.

# General/Server Configs
(Found in "roundabout.json" for singleplayer and "roundabout-server.json" for multiplayer servers)
* g