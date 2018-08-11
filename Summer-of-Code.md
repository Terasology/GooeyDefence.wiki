 [[<- back|Home]] | [[home|Home]]  
[![Header](../wiki/images/Header.png)](../)  
# Project objectives
The primary purpose of this project was to add an additional game modes to Terasology. In particular, a [Tower Defence](https://en.wikipedia.org/wiki/Tower_defense) game. However, the project also has a secondary motivation to showcase how the sandbox nature and extensiblity of Terasology. As such it aimed to implement a Tower Defence in a uniquely Terasology method.

# Project Experience
This project involved both actual programming in implementing the features, but also design to ensure the systems can be extended, and documentation so they can be used. The project also was almost wholly self managed, with weekly meetings conducted with Terasology Mentors.  
In order to deliver all the features listed in the [project proposal](https://docs.google.com/document/d/1DN4LxL8nSd9ZUbqhpXIfasmm8PQykJonOw7nUpKXpoo/edit?usp=sharing) I had to both carefully allocate and plan the features into weekly objectives, and provide the self-motivation to implement the features in that timeframe.  

As part of this project I also intended to combine the work I have produced with that provided in other modules. For instance the pathfinding implementation used was [Flexible Pathfinding](https://github.com/Terasology/FlexiblePathfinding) and both the Economy and Upgrading code are intended to be extracted and used by other projects. Unfortunately that was not possible during the Summer of Code but was/will be completed shortly after.

# Key areas of work
The two main areas of work that will be extracted into their own modules are the [[Shop/Economy system|Shop System]]and the [[Upgrading systems|Upgrading]]. There is intentions to merge them with the code from [Gookeeper](../../Gookeeper), another GSoC project.  
UI work was also added to allow components to be displayed easily and I intend to port that to the base engine.  
Systems for the building of towers is also potentially to be placed into a Multiblock modules.

Code that is specific to this project includes:  
The enemy and wave managers that control the enemies, spawning and moving them around as needed.  
The tower systems that handle integrating and automatically calling all the different blocks in a tower.  
The implementations of all the [[Targeters]] and [[Effectors]] in the project.  
The world generation system which produces the game field and dome.  
Numerous other small systems which work together to enhance all the above.  

# Links
* [Project proposal](https://docs.google.com/document/d/1DN4LxL8nSd9ZUbqhpXIfasmm8PQykJonOw7nUpKXpoo/edit?usp=sharing)
* [Periodic progress updates](https://forum.terasology.org/threads/gsoc-2018-tower-defence.2178/)
* [The code itself](../)