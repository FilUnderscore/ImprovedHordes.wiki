To begin creating/modifying hordes, open the `hordes.xml` file located in the mod's `Config/ImprovedHordes` folder.

# Structure of the hordes.xml file
`<hordes>` - root tag of the xml file, all hordes and their respective horde groups go between this tag and the enclosing `</hordes>` tag.

`<horde type="wandering">` - defines the list of wandering hordes that can occur in-game.

`<horde type="scouts">` - defines the list of scout hordes that can be spawned in-game.

`<horde type="scout">` - defines the list of scout zombie hordes that can be called by scouts in-game.

# Defining a new horde group
A horde group is defined as a list of entities that can/will spawn depending on the settings given to them inside the horde group.

## Layout of a horde group

We will now look at the layout of a horde group with an example of the Wolfs wandering horde group.
```
<hordegroup name="Wolfs" weight="0.5" prefWeekDay="1,2,3,6" maxWeeklyOccurrences="1">			
    <gs min="10" countIncPerGS="0.033">
        <entity biomes="desert,snow" name="animalCoyote" minCount="1" maxCount="6"/>
        <entity biomes="pine_forest,burnt_forest" name="animalWolf" minCount="2" maxCount="6"/>
    </gs>
			
    <gs min="50" countIncPerGS="0.025">
        <entity biomes="pine_forest,desert,wasteland,burnt_forest" name="animalDireWolf" minCount="1" maxCount="3"/>
        <entity biomes="snow" name="animalMountainLion" minCount="1" maxCount="3"/>
    </gs>
</hordegroup>
```

***

Let's simplify it to get a better understanding of how the basics work.
```
<hordegroup name="Wolfs">
    <entity name="animalWolf" minCount="2" maxCount="6"/>
</hordegroup>
```

`<hordegroup name="Wolfs">` defines the horde group and its name. 
`<entity name="animalWolf" minCount="2" maxCount="6"/>` defines the entity with the name "animalWolf" as defined in the game's `entityclasses.xml` file. 

`minCount` determines the minimum number of entities to spawn (wolves in this case). 

`maxCount` determines the maximum number of wolves to spawn. 

In this case we want between 2 to 6 wolves to spawn. Because we have not defined any additional tags to tell the game how to handle any specific circumstances, a random amount of wolves between 2 and 6 will be spawned.

***

We can now look at the other horde group attributes and see what they do.

`<hordegroup name="Wolfs" weight="0.5" prefWeekDay="1,2,3,6" maxWeeklyOccurrences="1">`

`weight` - this attribute controls the likelihood of this horde group happening from all the other defined horde groups. If this attribute is not defined, the default weight will be set to 1.0.

`prefWeekDay` - this attribute determines the days in the wandering week in which the spawn chance of this horde group is the highest. The default is all days.

`maxWeeklyOccurances` - this attribute determines how many times a horde group can occur per wandering week. The default is no limit.