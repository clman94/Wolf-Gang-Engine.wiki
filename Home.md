# Wolf-Gang Engine
###### (This document is WIP)
The Wolf-Gang Engine is a 2D, RPG-styled engine for creating extremely interactive scenes. The goal is to encourage expressiveness in storytelling and the flexibility to do things as you please.

This flexibility also means that this engine will not be simple. It is primarily designed for those with a good grasp on programming so it may not be suitable for beginners.

This document will describe most (if not all) thingys and things related to the engine. I'll try to provide details and examples of usage as well. Hopefully; it ain't too messy....

## Basic Concepts
###Units
With the current version, one unit in the engine is 32x32 pixels. Decimal numbers are allowed most of the time to offset.


## The Game
In order to use the game, you must setup the game. Settings that define most of the resources and various other things are placed in the xml file "game.xml".

In the file "data/game.xml":
```xml
<game>
	<scene  path="data/scenes/scene1.xml"/>
	<player texture="somedude1"/>
	
	<narrative>
		<box  texture="textureofbox" atlas="atlasname"/>
		<font path="data/font.ttf" size="60" scale="0.25"/>
		
		<expressions>
		</expressions>
	</narrative>
	
	<!-- Path to texture file -->
	<textures path="data/textures"/>
	
	<sounds>
	    <!-- <nameofsound path=""/> -->
	</sounds>
</game>
```


## Textures
Textures are the basis of most (pretty much all) graphics in this engine. I highly recommend PNG format. Wait, no... **I require it**. The PNG format uses lossless compression meaning your image is _not downgraded or decreased in quality_. It's under the zlib license which means you can use your game any way you want without any royalties or whatnot.

The engine checks for png files in the ```data/textures``` folder and associates an xml file _of the same name in the same directory_ to it to use as the atlas. For example; if you have texture ```data/textures/foo.png```, its atlas would be at ```data/textures/foo.xml```.

**NOTE**: Every texture will need a unique name even if they are in separate subdirectories.

### Atlas
Texture Atlases allow you to split up your textures into regions that can be rendered individually. Tiles in tilemaps, animations, and character/entity walk cycles are defined in these as well (which will be discussed later).
Each atlas has its own file and these are bound to a texture with the same name.
Here is a starting point:
```xml
<atlas>
    <!-- <nameofregion x="" y="" w="" h=""/> -->
    <!-- <cyclename:nameofregion x="" y="" w="" h=""/> -->
    
    <!-- <nameofregion x="" y="" w="" h="" frames="" interval=""/> -->
    <!-- <cyclename:nameofregion x="" y="" w="" h="" frames="" interval=""/> -->
</atlas>
```

### Animations
Animations are all defined in the atlas of the texture (as seen above). An atlas entry becomes an animation when the attributes "frames" and "interval" are set. An animation frame begins at the current location in the entry and then it moves to the right for each frame. Simple. _Hopefully._
```xml
<!-- Is animation -->
<nameofregion x="" y="" w="" h="" frames="" interval=""/>

<!-- Is not animation -->
<nameofregion x="" y="" w="" h=""/>
```

### Character walk-cycles
Walk-cycles, for character entities, are defined entirely in the atlas through the name of the atlas entry. In the name you start with the name of the walk cycle you want, add a colon (':'), and then end with the name of the direction.

```xml
<!-- Basic format -->
<walkcycle:direction x="" y="" w="" h=""/>

<!-- Example Walk-cycle -->
<mywalkcycle:default x="" y="" w="" h=""/>  <!-- The default entry when no direction is set -->
<mywalkcycle:left    x="" y="" w="" h=""/>
<mywalkcycle:right   x="" y="" w="" h=""/>
<mywalkcycle:up      x="" y="" w="" h=""/>
<mywalkcycle:down    x="" y="" w="" h=""/>
```

All character entities default at the "default" walk-cycle (More specifically: Entry named "default:default") when they are created.

## The scene
A scene is comprised of an "xml" file and an "as" file. The xml file contains the settings of the scene. The "as" file ( *A*ngel*S*cript) contains the script that will be executed. If you thought that was actionscript, you thought wrong.

## Setting up the scene
First, we must specify its settings in the xml file. Here's a template to start:
```xml
<scene name="Name of scene (this is used in saves)">

    <!-- The camera will try not to view outside this
         boundary unless it is less than the size of
         the screen. -->
	<boundary w="" h=""/>
	
	<!-- Tilemap -->
	<map>
		<texture><!-- Put the name of the texture for the tilemap here --></texture>
		<!-- ...Layers here... -->
	</map>
	
	<!-- Path to the script that the scene with execute -->
	<script path=""/>
	
	<!-- Predefined entities/characters
	     Tbh, this is quite useless. There is much more control
	     in scripts. -->
	<entities>
	    <!-- <nameofentityinscene x="" y="" texture=""/> -->
	</entities>
	<characters>
	    <!-- <nameofentityinscene x="" y="" texture=""/> -->
	</characters>

    <!-- Collision Boxes! -->
	<collisionboxes>
	    <!-- Create a wall -->
	    <!-- <wall x="" y="" w="" h=""/> -->
	</collisionboxes>
</scene>
```
Now for the script. Angelscript is the main scripting language in the Wolf-Gang engine.
Scripts got *alot* more to them but here is a basic starting point:
``` C++
[start]
void helloworld()
{
    say("Hello World!"); // Say thing
    narrative::hide();   // When done with the narrative, close it.
}
```
All you need to do is refer the path of this script in the ```<script>``` element in the scenes xml file and it will execute it.

Yay, you now have a scene! This is minimal you'll need for a working scene. I recommend placing both scene files in the "scenes" folder.

## The Start
As you may have noticed in the script above, there is a thingy before the function: ```[start]```

This tells the engine that this function should start when the scene starts.
The great thing about this is that you can have several functions declared with this and each function will start at the exact same time. Which means that there can be several functions running at once:
```C++
[start]
void dothing()
{
    ...
}

[start]
void alsodothing() // At the same time
{
    ...
}
```

This is especially useful when having a function handling some logic or something and then another function does magical effects. So there is a nice "separation of concerns" (I guess...).

## The triggers
Triggers and buttons are defined kinda like the start thingy above but it only calls the function when a collision box has been activated by the player.

The trigger. Activates when the player walks over it.
```C++
[trigger x=1 y=2 w=2 h=3]
void trigger_thing()
{
    // Do things
}
```

The button. Activates when the player hits the activate button (Enter or Z) while facing it.
```C++
[button x=1 y=4 w=1 h=1]
void button_thing()
{
    // Do things
}
```
Note: A trigger is called once at a time. So if your stand on one, it pretty much doubles a loop unless you use the "once_flag" function described later down below.

You can also add a "vec" parameter and the engine will give the position of the pointin which it was triggered at:
```C++
[trigger x=1 y=2 w=2 h=3]
void trigger_thing(vec pPosition)
{
    // Do things
}
```

## The infinite loop
Yes. You can use them. If fact, use them all the time. Don't feel guilty if you do. Just remember to add ```yield()``` at the end of the loop. This gives control back to the engine and it will return in the next frame. If you don't do this, you will be stuck in a nightmare-inducing dilemma.

```C++
while (true)
{
    // Do the things
    yield();
}
```

## Scripting Documentation
You can find documentation of script functions and their usage [here](https://clman94.github.io/WGE-Documentation/index.html).

## Some tips
**CTRL + R restarts the scene.** It is a little buggy at times but it is very useful when you are writing scene scripts.

**CTRL + E opens the editor display.** This gives you a convenient tool that displays the current tile your mouse is located at so you can visually pinpoint the location to position things at.

**Separate things into functions often.** I personally think a function name is more effective than a comment.

**Naming/style consistency.** Don't get confused over what is what!

**Small scenes!** Big scenes are _hard_ to maintain. Keep things simple. Best idea is to allocate one scene per room.