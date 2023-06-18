To change settings for the Improved Hordes 7 Days to Die Mod, open the file `settings.xml` in the mod's `Config/ImprovedHordes` folder. Changes are applied on game restart.

# List of Settings
### max_entities_spawned_per_player
This setting determines how many horde zombies are alive at any given time per player (per player group). A player group is defined by the players within view distance of each other. To disable this setting and allow all entities within a horde to spawn at once, set to `-1`.

The default setting is `16` entities.
## Threading
### max_horde_threads
This setting determines the number of maximum threads to use for horde simulations / updates. Setting this number too high can cause stuttering.

The default setting is `4` threads.

### max_cluster_threads
This setting determines the number of maximum threads to use for updating loading horde clusters. Setting this number too high can cause stuttering.

The default setting is `2` threads.
## World Spawn Limits
### max_horde_density
This setting determines the maximum horde density that a horde can have. Horde density is essentially a multiplier that is used on top of the counts defined in the `hordes.xml` file to determine the number of entities to spawn in a horde.

The default setting is `2.0`.
### max_world_density
This setting determines the maximum horde density that can occupy the world at any given time (cumulative of all hordes in the world). The world will not be populated with anymore hordes after this number is reached.

The default setting is `500.0`.
## Horde Merge Distances
### loaded_merge_distance
This setting determines the minimum distance between 2 or more hordes to merge when loaded within view distance. Merging is not a guaranteed act however, and relies on random chance and whether the collective goals of all hordes nearby are aligned with one another.

The default setting is `10` m.
### unloaded_merge_distance
This setting determines the minimum distance between 2 or more hordes to merge when not loaded within view distance. Merging is not a guaranteed act however, and relies on random chance and whether the collective goals of all hordes nearby are aligned with one another.

The default setting is `50` m.