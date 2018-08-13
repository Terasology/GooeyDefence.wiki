 [[<- back|Home]] | [[home|Home]]  
[![Header](../wiki/images/Header.png)](../)  

# Contents
_(Please note that all links in this document point to the latest version of the files rather than static versions._  
_However, all work on the project will cease between the end of the final evaluations and the announcement of results)_
* [Project Objectives](#project-objectives)
* [Project Experience](#project-experience)
* [Main Work Areas](#overview-of-work-areas)
  * [Pathfinding](#movement--pathfinding)
  * [Tower Building](#tower-building-system)
  * [Tower Manager](#tower-management)
  * [Upgrading](#upgrading-system)
  * [UI component parsers](#ui-component-pasers)
  * [Major UI Screens](#major-ui-screens)
* [Summary of all work links](#links-to-work)

# Project objectives
[back](#contents)  
The primary purpose of this project was to add an additional game modes to Terasology. In particular, a [Tower Defence](https://en.wikipedia.org/wiki/Tower_defense) game. However, the project also has a secondary motivation to showcase how the sandbox nature and extensiblity of Terasology. As such it aimed to implement a Tower Defence in a uniquely Terasology method.

# Project Experience
[back](#contents)  
This project involved both actual programming in implementing the features, but also design to ensure the systems can be extended, and documentation so they can be used. The project also was almost wholly self managed, with weekly meetings conducted with Terasology Mentors.  
In order to deliver all the features listed in the [project proposal](https://docs.google.com/document/d/1DN4LxL8nSd9ZUbqhpXIfasmm8PQykJonOw7nUpKXpoo/edit?usp=sharing) I had to both carefully allocate and plan the features into weekly objectives, and provide the self-motivation to implement the features in that timeframe.  

As part of this project I also intended to combine the work I have produced with that provided in other modules. For instance the pathfinding implementation used was [Flexible Pathfinding](https://github.com/Terasology/FlexiblePathfinding) and both the Economy and Upgrading code are intended to be extracted and used by other projects. Unfortunately that was not possible during the Summer of Code but was/will be completed shortly after.

# Overview of work areas
[back](#contents)  
The two main areas of work that will be extracted into their own modules are the [[Shop/Economy system|Shop System]]and the [[Upgrading systems|Upgrading]]. There is intentions to merge them with the code from [Gookeeper](../../Gookeeper), another GSoC project.  
UI work was also added to allow components to be displayed easily and I intend to port that to the base engine.  
Systems for the building of towers is also potentially to be placed into a Multiblock modules.

Code that is specific to this project includes:  
The enemy and wave managers that control the enemies, spawning and moving them around as needed.  
The tower systems that handle integrating and automatically calling all the different blocks in a tower.  
The implementations of all the [[Targeters]] and [[Effectors]] in the project.  
The world generation system which produces the game field and dome.  
Numerous other small systems which work together to enhance all the above.  

## Movement & Pathfinding
[back](#contents)  
In order to move the enemies I employed a mixture of custom movement code an existing pathfinding code.  
Enemies store the next position they are currently trying to move towards. Each frame they have their position directly moved towards this goal. When they reach the goal, the next one in the path is selected. When they reach the end of the path they notify other systems of this.  
Rather than use the inbuilt physics system to move the enemies using either forces or velocity I chose to directly alter their coordinates. This is because the enemies will _always_ follow the same path and cannot have their movement altered. Thus the more complex options are overkill and introduce bugs in making the movement smooth.

The actual action of moving the enemies is packaged into a separate system and is used by the visual effects system to move the bullets from tower attacks

Code is located in the [`movement` package](../tree/master/src/main/java/org/terasology/gooeyDefence/movement) & [`EnemyManager` class](../tree/master/src/main/java/org/terasology/gooeyDefence/EnemyManager.java) and partially in [the re-pathing PR](../pull/4) and [climbing PR](../pull/5)

## Tower Building system
[back](#contents)  
Terasology uses an Entity Component System (ECS) architecture, which means that each block in the game which has 'complex' properties (anything beyond just existing really) has an associated entity. In order to bind multiple blocks in a tower together I create an new entity which simply contains a two way link between itself and all the block entities.  
This also raises the problem of needing to be able to add or remove blocks from the tower.  
To manage this when a block is removed, I destroy the tower entity and re-build the tower block by block. When adding a block I check how many towers it is touching and merge them as needed.

Code is located in the [`TowerBuildSystem` class](../tree/master/src/main/java/org/terasology/gooeyDefence/towers/TowerBuildSystem.java) and partially in the [tower manager overhaul PR](../pull/9)

## Tower Management
[back](#contents)  
Towers firing is a coordination between three elements. Attack rates are determined by [[Targeters]] so an internal counter is set for each of those that will fire when any given targeter is to fire. On firing, an event is sent against the attacking targeter. As events can be filtered for specific properties, only the system that implements that targeter is called, which handles the process of selecting the enemies to fire.  
Then, the [[Effectors]] on the tower are sequentially on each enemy, using the same process of sending events. This means that they are automatically called to apply their effect when needed.

As this is one of the main areas that this module can be extended, the code is structured to be as easy to use as possible. New types of either [[Effectors]], [[Targeters]] or [[Cores]] are automatically found and added to various systems using runtime reflection to scan for subclasses of a base abstract class for each type.  
Additionally The method of implementing logic for the block types is the same as applying logic for any other system in Terasology. 

Code can be found in the [`towers` package](../tree/master/src/main/java/org/terasology/gooeyDefence/towers) and the [Tower Manager Overhaul PR](../pull/9)

## Upgrading system
[back](#contents)  
Each block in the tower can be upgraded using a specific UI screen, _(Details of how the upgrades are displayed to the player are in the next sections)_, and upgrades can be specified in a plaintext asset format. This allows for easy use of this system as it is also the main extension point.  
This format contains a link to which part of the entity should be upgraded as well as a key-value list of which fields should be changed by what amount. The system then uses reflection to alter the fields by the given values. Currently the system is limited to numbers, as it doesn't make sense to increase or decrease a String or Enum value.  
For example, this is a section of the upgrade data for the [Poison Effector](../tree/master/src/main/java/org/terasology/gooeyDefence/towers/effectors/PoisonEffectorComponent.java) [(src)](../tree/master/assets/prefabs/blocks/effectors/PoisonEffector.prefab):
```javascript
    "upgrades": [
      {
        "upgradeName": "Damage",
        "stages": [
          {
            "cost": 5,
            "values": {
              "damage": 2
            }
          },
          ...
      }, {
        "upgradeName": "Poison Damage",
        "stages": [
          {
            "cost": 5,
            "values": {
              "poisonDamage": 1
            }
          },
          ...
      }, {
        "upgradeName": "Poison Duration",
        "stages": [
          {
            "cost": 5,
            "values": {
              "poisonDuration": 500
            }
          },
          ...
```

The code for this is contained within the [`upgrading` package](https://github.com/Terasology/GooeyDefence/tree/master/src/main/java/org/terasology/gooeyDefence/upgrading) and the [Upgrading PR](../pull/19)

## UI Component Parsers
[back](#contents)  
In order to display both the stats from the tower blocks, as well as the changes from a given upgrade the values from the upgrades need to be changed into human-readable formats. An example of this is changing multipliers from `1.5` to `150%`, attack speeds from `200` to `4 attacks/s` or time from `1500` to `1.5s`.  
In order to achieve this I create a new class called a `UIParser` which contains two default methods. The first returns the class this parser applies to and the second a mapping of all the fields to display and the names to use when displaying them. Then, for each field returned in the map, a method should exist on the parser which has a return type of `String` and two parameters. The first a `boolean` and the second the type of the field in question. This is then used to convert from the raw value into the human-readable string.  
These `UIParsers` are registered automatically using reflection an likewise the fields are automatically called based on a specific name format and the parameters.

For example, this is what the parser for the [Poison Effector](../tree/master/src/main/java/org/terasology/gooeyDefence/towers/effectors/PoisonEffectorComponent.java) looks like. (_I've removed javadoc to shrink it down_) [(src)](../tree/master/src/main/java/org/terasology/gooeyDefence/ui/componentParsers/effectors/PoisonParser.java):
```java
public class PoisonParser extends DamageParser {
    @Override
    public Class<? extends Component> getComponentClass() {
        return PoisonEffectorComponent.class;
    }
    @Override
    public Map<String, String> getFields() {
        Map<String, String> result = new HashMap<>();
        result.put("damage", "Initial Damage");
        result.put("poisonDamage", "Damage Over Time");
        result.put("poisonDuration", "Poison Duration");
        return result;
    }
    public String poisonDuration(boolean isUpgrade, int value) {
        return (isUpgrade ? "+" : "") + convertDuration(value);
    }
    public String poisonDamage(boolean isUpgrade, int value) {
        return (isUpgrade ? "+" : "") + String.valueOf(value);
    }
}
```

This code can be found in the [`upgrading` package](../tree/master/src/main/java/org/terasology/gooeyDefence/upgrading) and the [Tower Screen PR](../pull/16)

## Major UI Screens
[back](#contents)  
The major UI screens are a mixture of both completely new screens and tweaks made to existing ones. For instance the [Death Screen] and [Shop Screen] both override and edit existing screens.  
This is done by utilising Terasology's "delta" and "overrides" systems which allows for assets to be altered or overwritten. As the UI format is specified in asset files this allowed me to make structural changes to the screens.  
For the logical changes I either changed the implementing class in the asset files to point to a new class, or used existing methods to overwrite values in the given screens.  
All UI uses Terasology's custom 'Nui' ui system. There was one change required to enhance on of the screens as well, which resulted in a PR to the engine.

Code can be found in the [`ui` package](../tree/master/src/main/java/org/terasology/gooeyDefence/ui) or one of the PR's for the screens
* [Death Screen PR](../pull/29)
* [HUD UI Elements PR](../pull/28)
* [Waves Screen PR](../pull/27)
* [Shop Screen PR](../pull/19)
* [Activate Screen PR](../pull/17)
* [Tower Screen Enhancements PR](../pull/16)
* [Tower Screen PR](../pull/15)

# Links to work
[back](#contents)  
* Pathfinding & Movement:
  * [`movement` package](../tree/master/src/main/java/org/terasology/gooeyDefence/movement)
  * [`EnemyManager` class](../tree/master/src/main/java/org/terasology/gooeyDefence/EnemyManager.java)
  * [Re-pathing PR](../pull/4)
  * [Climbing PR](../pull/5)
* Tower Building
  * [`TowerBuildSystem` class](../tree/master/src/main/java/org/terasology/gooeyDefence/towers/TowerBuildSystem.java)
  * [Tower Manager Overhaul PR](../pull/9)
* Tower Manager
  * [`towers` package](../tree/master/src/main/java/org/terasology/gooeyDefence/towers)
  * [Tower Manager Overhaul PR](../pull/9)
* Upgrading
  * [`upgrading` package](https://github.com/Terasology/GooeyDefence/tree/master/src/main/java/org/terasology/gooeyDefence/upgrading)
  * [Upgrading PR](../pull/19)
* UI Component Pasers
  * [`upgrading` package](https://github.com/Terasology/GooeyDefence/tree/master/src/main/java/org/terasology/gooeyDefence/upgrading)
  * [Tower Screen PR](../pull/16)
* Major UI Screens
  * [`ui` package](../tree/master/src/main/java/org/terasology/gooeyDefence/ui)
  * [Death Screen PR](../pull/29)
  * [HUD UI Elements PR](../pull/28)
  * [Waves Screen PR](../pull/27)
  * [Shop Screen PR](../pull/19)
  * [Activate Screen PR](../pull/17)
  * [Tower Screen Enhancements PR](../pull/16)
  * [Tower Screen PR](../pull/15)
* Misc Engine work
  * [Scrollable Area Refactor](https://github.com/MovingBlocks/Terasology/pull/3428)
  * [Inventory Extraction](https://github.com/MovingBlocks/Terasology/pull/3419)
  * [Tweaks to IntelliJ IDE](https://github.com/MovingBlocks/Terasology/pull/3368)
  * [Method to set entity per location](https://github.com/MovingBlocks/Terasology/pull/3369)
  * [Tidy up Render logging](https://github.com/MovingBlocks/Terasology/pull/3396)
* [Project proposal](https://docs.google.com/document/d/1DN4LxL8nSd9ZUbqhpXIfasmm8PQykJonOw7nUpKXpoo/edit?usp=sharing)
* [Periodic progress updates](https://forum.terasology.org/threads/gsoc-2018-tower-defence.2178/)
* [The code itself](../tree/master/src)