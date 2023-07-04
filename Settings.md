To change settings for the Improved Hordes 7 Days to Die Mod, open the file `settings.xml` in the mod's `Config/ImprovedHordes` folder. Changes are applied on game restart.

# List of Settings
### max_entities_spawned_per_player
This setting determines how many horde zombies are alive at any given time per player (per player group). A player group is defined by the players within view distance of each other. To disable this setting and allow all entities within a horde to spawn at once, set to `-1`.

The default setting is `16` entities.
## World Spawn Limits
### max_horde_density
This setting determines the maximum horde density that a horde can have. Horde density is essentially a multiplier that is used on top of the counts defined in the `hordes.xml` file to determine the number of entities to spawn in a horde.

The default setting is `2.0`.
### density_per_km_squared
This setting is used to determine the maximum horde density that can occupy the world at any given time (cumulative of all hordes in the world). The max world density is calculated as such: `density_per_km_squared * world_size_in_km^2`

The world will not be populated with anymore hordes after the max world density number is reached.

The default setting is `9.3`.
### horde_biome_multiplier
This setting determines the biome multiplier applied to horde spawning (densities and frequency). A higher number means more hordes per km^2 and denser hordes.

The default setting is `0.5`.
### horde_biome_curve_scale
This setting determines the scaled biome multiplier applied to all biomes on top of the `horde_biome_multiplier` setting. This setting mainly affects the wasteland, not so much other biomes. A higher number means more hordes per km^2 and denser hordes.

The default setting is `2.0`.
## Horde Merge Distances
### loaded_merge_distance
This setting determines the minimum distance between 2 or more hordes to merge when loaded within view distance. Merging is not a guaranteed act however, and relies on random chance and whether the collective goals of all hordes nearby are aligned with one another.

The default setting is `10` m.
### unloaded_merge_distance
This setting determines the minimum distance between 2 or more hordes to merge when not loaded within view distance. Merging is not a guaranteed act however, and relies on random chance and whether the collective goals of all hordes nearby are aligned with one another.

The default setting is `50` m.
## Horde Populator Settings
### wandering_animal_wilderness_sparsity
This setting determines the sparsity of wandering animal hordes (i.e. deer, boars, chicken, rabbits) in the wilderness. The number is a multiplier which represents how sparse (evenly dispersed) hordes should be from each other.

The default setting is `64`.
### wandering_animal_enemy_wilderness_sparsity
This setting determines the sparsity of wandering animal enemy hordes (i.e. wolves, bears, vultures, etc.) in the wilderness.

The default setting is `32`.
### wandering_enemy_wilderness_sparsity
This setting determines the sparsity of wandering enemy hordes (i.e. zombies) in the wilderness.

The default setting is `32`.
### wilderness_horde_repopulation_days
This setting determines the number of days between location respawns in the wilderness for wandering hordes.

The default setting is `7` days.
### zone_horde_repopulation_days
This setting determines the number of days between location respawns in the wilderness for zone wandering hordes (i.e. hordes that spawn in cities/towns).

The default setting is `7` days.
## Events
### event_chunk_radius
This setting determines the radius of chunks nearby that events will influence interest levels of temporarily (cumulatively until expiry).

The default setting is `3` chunks.
### event_interest_distance_multiplier
This setting determines the multiplier for event interest distance calculations. A smaller value means that less events will be reported to hordes further away.

The default setting is `0.5`.