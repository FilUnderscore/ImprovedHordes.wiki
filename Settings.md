To change settings for the Improved Hordes 7 Days to Die Mod, open the file `settings.xml` in the mod's `Config/ImprovedHordes` folder. Changes are applied on game restart.

# List of Settings
### max_alive_per_horde_player
This setting determines how many horde zombies are alive at any given time per player (per player group). A player group is defined by both the wandering horde `horde_player_group_dist` and scout horde `chunk_radius` settings, see both below.

The default setting is `10`.
## Wandering Hordes
### enabled
This setting determines whether custom wandering hordes are enabled. When disabled, the game uses the vanilla wandering horde system.

The default setting is `true`.
### horde_player_group_dist
This setting determines how close players have to be to be automatically sorted into a player horde group. A player horde group functions similarly to a party, however the average position of the players and their gamestage (the group gamestage is calculated similarly to the party gamestage) is used to calculate horde spawn positions & horde difficulty.

The default setting is `400`m.
## Wandering Horde Schedule
**Note:** Any changes made to the schedule will be applied the next time the wandering week ends, or if you type `improvedhordes wandering reset` in the in-game console (requires permission level 0). This will reset all the occurrences for the week however.
### days_per_wandering_week
This setting determines how long a week in the schedule is.

The default setting is `7` days.
### hrs_in_week_to_first_occurrence
This setting determines the length of time (in in-game hours) required to pass after the schedule is reset, before wandering hordes can start spawning.

The default setting is `0` hours.
### hrs_in_week_for_last_occurrence_max
This setting determines the maximum length of time (in in-game hours) that the wandering horde schedule is allowed to schedule hordes in. This period of time is between both the `hrs_in_week_to_first_occurrence` and `hrs_in_week_for_last_occurrence_max` settings.

The default setting is `156` hours (`Day 7 12:00 pm`).
### min_hrs_between_occurrences
This setting determines the minimum amount of time (in in-game hours) between occurrences.

The default setting is `6` hours.

### min_occurrences
This setting determines the minimum number of occurrences allowed to be scheduled in the wandering horde schedule.

The default setting is `6`.

**Note:** Depending on the length of the schedule, the minimum is not 100% guaranteed and the game log will tell you how many possible occurrences were scheduled in the time available during the scheduled week.
### max_occurrences
This setting determines the maximum number of occurrences allowed to be scheduled in the wandering horde schedule.

The default setting is `8`.
### feral_horde_chance
This setting determines the random chance that a wandering horde is scheduled as a feral horde. A feral wandering horde is a wandering horde that approaches the center of your player horde group's location and roams around for some time.

The default setting is `0.5` (50% chance).
## Scout Hordes
### enabled
This setting determines if the custom Improved Hordes scout hordes are used in place of the default vanilla scout hordes.

**Note: This will not disable scout hordes in the game, to do this, set this setting to `true` and use the [No Screamer Scouts Add-on](https://github.com/FilUnderscore/ImprovedHordes-Addons/releases/latest).**

The default setting is `true`.
### chunk_radius
This setting determines the radial area in chunks that scouts can detect heat map events and are notified to their location. Additionally, this setting also groups players near heat maps for a more balanced difficulty spawned scout zombie horde.

The default setting is `4` chunks.
### max_scout_hordes_active_per_player_group
This setting determines the number of scout zombie hordes that can be active in any given area (defined by the `chunk_radius` setting). Scout zombie hordes are the zombie hordes summoned when a scout screams.

The default setting is `3` hordes.
## Horde Generator
### horde_per_player
This setting determines whether the generated horde is bigger and longer by multiplying the initial count of zombies by the number of players in the group. This only works in groups of 2 or more.

The default setting is `false`.
## Heat Tracker
### enabled
This setting determines whether the Heat Tracker feature for higher difficulty hordes in high heat areas, and patrol hordes, are active.

The default setting is `true`.
### radius
This setting determines the radius of area that maximum heat is applied to (100%). Also groups players in this squared radius for patrol horde difficulty.

The default setting is `3` chunks.
### hrs_before_full
This setting determines the number of hours before the heatmap fills up by remaining in one area for a long time.

The default setting is `168` hours.
### hrs_before_decay
This setting determines the number of hours before the heatmap can start to decay. The timer is reset if the area is revisited within the same day.

The default setting is `24` hours.
### hrs_to_fully_decay
This setting determines the number of hours before the heatmap can fully decay. This amount of time scales depending on the amount of heat in an area.

The default setting is `96` hours.
### event_multiplier
This setting determines the multiplier to multiply standard heatmap activities by.

The default setting is `0.01` (1%).
## Horde AI
### sense_dist
This setting determines the distance at which hordes can sense players nearby.

The default setting is `80`m.
### threshold
This setting determines the threshold before players nearby (within the `sense_dist`) are sensed.

The default setting is `20`.
### advanced_settings
#### wander_time
This setting determines the number of ticks that horde entities will wander before moving on.

**Note: This is a global setting and will affect the wander time of all hordes.**

The default setting is `90` ticks.