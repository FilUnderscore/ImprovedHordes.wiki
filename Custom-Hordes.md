To begin creating/modifying hordes, open the `hordes.xml` file located in the mod's `Config/ImprovedHordes` folder.

# Structure of the hordes.xml file
`<hordes>` - root tag of the xml file, all hordes and their respective horde groups go between this tag and the enclosing `</hordes>` tag.

`<horde type="wandering_enemy">` - defines the list of zombie wandering hordes that can occur in-game.

`<horde type="wandering_animal">` - defines the list of animal wandering hordes that can occur in-game.

`<horde type="wandering_enemy_animal">` - defines the list of aggressive animal wandering hordes that can occur in-game.

`<horde type="screamer">` - defines the list of screamer hordes that can occur in-game.

# Defining a new horde group
A horde group is defined as a list of entities that can/will spawn depending on the settings given to them inside the horde group.

## Layout of a horde group

We will now look at the layout of a horde group with an example of the Wolves wandering horde group.
```xml
<group name="Wolves" chance="0.1">
    <entity biomes="desert,snow" name="animalCoyote" minCount="1" maxCount="2"/>
    <entity biomes="pine_forest,burnt_forest" name="animalWolf" minCount="2" maxCount="4"/>

    <entity time="night" biomes="pine_forest,desert,wasteland,burnt_forest" name="animalDireWolf" minCount="1" maxCount="2"/>
    <entity biomes="snow" name="animalMountainLion" minCount="1" maxCount="2"/>
</group>
```

***

## Basics
Let's simplify it to get a better understanding of how the basics work.
```xml
<group name="Wolves">
    <entity name="animalWolf" minCount="2" maxCount="6"/>
</group>
```

`<group name="Wolfs">` defines the horde group and its name.

`<entity name="animalWolf" minCount="2" maxCount="6"/>` defines the entity with the name "animalWolf" as defined in the game's `entityclasses.xml` file. 

`minCount` determines the minimum number of entities to spawn (wolves in this case). 

`maxCount` determines the maximum number of wolves to spawn. 

In this case we want between 2 to 6 wolves to spawn. Because we have not defined any additional tags to tell the game how to handle any specific circumstances, a random amount of wolves between 2 and 6 will be spawned.

***

## Additional attributes
### Horde Group

We can now look at the other horde group attributes and see what they do.

```xml
<group name="Wolves" weight="0.5">
```

`weight` - this attribute controls the likelihood of this horde group happening from all the other defined horde groups. If this attribute is not defined, the default chance will be set to 1.0.

**Note:** These attributes are all optional and will default to their default values if unspecified.

### Entity

If we want to group hordes together, or pick randomly from an entity group, we need to use a different attribute in place of the `name` attribute.

We can make use of the `group` attribute like so to have the horde spawner pick randomly from a defined entity group from the game's `entitygroups.xml` file:

```xml
<entity group="ZombiesAll" minCount="3" maxCount="20"/>
```

***

## Conditions

Now we can choose to tell the game certain information when generating the horde group. We have two options, we can first of all tell the game to adjust the horde to the game stage by following certain conditions we specify. And we can also tell the game to spawn certain entities in certain biomes, and at certain times of the day.

### Game Stage

Let's start with the game stage:

```xml
<gs min="10">
    <entity name="animalWolf" minCount="2" maxCount="6"/>
</gs>
```

We first define a game stage with the `<gs>` tag enclosed by the `</gs>` tag. In this example we have specified a minimum game stage of 10 using the `min` attribute.

So now that we have done that, the game will now only consider spawning wolves if our game stage is 10 or higher. This means that if our game stage does not meet the criteria (i.e. is lower than 10), then wolves will not be spawned. This is applied to all the game stage conditions in the horde group, if none of them are met the horde group will not be considered and will be left out of the potential horde pool when a horde is spawned. Additionally, if no horde groups could meet the conditions set inside them, no horde will spawned.

***
#### Additional Game Stage Attributes
Let's now take a look at the additional attributes we can assign to the game stage condition `<gs>` tag.

`max` - this attribute determines the maximum game stage that after bypassing will no longer evaluate the game stage condition tag, meaning the entities specified within the `<gs>` and `</gs>` tags will no longer be considered.

`increaseEvery` - this attribute determines how many more entities will be spawned every X game stages. If this attribute is specified instead of `max`, the count will no longer be automatically calculated, and this value will be used to determine the number of entities spawned depending on the game stage.

**Additional Note:** Game Stage conditions can be nested and will be evaluated in that order.

***

### Biomes

Next, let's look at the entity biome spawn limiter.

```xml
<entity biomes="pine_forest,burnt_forest" name="animalWolf" minCount="2" maxCount="6"/>
```

The `biomes` attribute tells the horde generator to only select this entity if the following conditions are met: if the biome id is either the `pine_forest` (Pine Forest) or `burnt_forest` (Burnt Forest). The biomes that we can choose from are the ones defined in the game's `biomes.xml` file. If the attribute is not specified then the default is all biomes.

***

### Time Of Day

Next, let's look at the time of day spawn limiter.

```xml
<entity time="night" biomes="wasteland" group="ZombiesWastelandNight" minCount="3" maxCount="20"/>
```

The `time` attribute tells the horde generator to only select this entity if the following condition is met: if the time of day is night (from 22:00 to the following morning). 

The currently available options are either: `day` or `night`. 

If the `time` attribute is unspecified, the entity will be allowed to spawn at any time of the day (both day and night).

***

## Conclusion

So looking back at the original example, we can now deduce how the horde will be spawned if this horde group is selected.

```xml
<group name="Wolves" weight="0.1">
    <entity biomes="desert,snow" name="animalCoyote" minCount="1" maxCount="2"/>
    <entity biomes="pine_forest,burnt_forest" name="animalWolf" minCount="2" maxCount="4"/>

    <entity time="night" biomes="pine_forest,desert,wasteland,burnt_forest" name="animalDireWolf" minCount="1" maxCount="2"/>
    <entity biomes="snow" name="animalMountainLion" minCount="1" maxCount="2"/>
</group>
```

This horde group has 1/10 a chance of spawning relative to other horde groups in the same horde type.

## Additional
### XPath
XPath can be used to provide integration between modlets and Improved Hordes. 

To begin integrating Improved Hordes with your modlet, create a folder titled `ImprovedHordes` in the `Config` directory of your modlet, and inside your modlet's `Config/ImprovedHordes` folder create a new `hordes.xml` file.

Inside your modlet's new `hordes.xml` file, ensure you declare a root node as with all other xpath edits, then you can make use of all the standard xpath syntax that the game supports for declaring/modifying horde groups.

For examples of xpath modlet integration with Improved Hordes, see the [Improved Hordes Add-ons repository](https://github.com/FilUnderscore/ImprovedHordes-Addons).