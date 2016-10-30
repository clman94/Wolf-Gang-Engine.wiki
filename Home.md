# Wolf-Gang Engine (This document is WIP)
The Wolf-Gang Engine is a 2D, RPG-styled engine for creating extremely interactive scenes. The goal is to encourage expressiveness in storytelling and the flexibility to do things as you please.

This flexibility also means that this engine will not be simple. You have to understand how the things work before it becomes easy.

This document will describe most (if not all) thingys and things related to the engine. I'll try to provide details and examples of usage as well. I hope it ain't too messy....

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

## Atlas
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

## Animations
Animations are all defined in the atlas of the texture (as seen above). An atlas entry becomes an animation when the attributes "frames" and "interval" are set. An animation frame begins at the current location in the entry and then it moves to the right for each frame. Simple. _Hopefully._
```xml
<!-- Is animation -->
<nameofregion x="" y="" w="" h="" frames="" interval=""/>

<!-- Is not animation -->
<nameofregion x="" y="" w="" h=""/>
```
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

## Flags
Flags should be used for *everything*. They allow you to change the flow of the game by choices the player has made or keep track of events as they happen. All flags are saved in the save file.

```C++
// Pretty self explanitory...
void set_flag   (string name)
void unset_flag (string name)
bool has_flag   (string name)

// This exits the function if a flag exists. Or create a new flag and continue.
// Very useful when you only want a function to execute "once". Use often.
void once_flag  (string name) // Just keyboard smash the name or something
```
The engine is optimized for containing lots of flags, so flag away~

## Vectors
The engine registers a type called "vec" which describes a position with x and y dimensions. This type features basic vector math for _fun_ stuff. You can create a temporary vector for function parameters or equations: `vec(x, y)`.

###### Operations
---
```C++
// Examples

vec myvec(2, 3);

// Arithmics (Pretty self explanitory)
myvec = vec(1, 1) + vec(2, 4);
myvec += vec(1, 1);
myvec -= vec(4, 3);
myvec += myvec;
myvec.x = 2;
myvec.y = 12*3;
// ...etc

// Scaling
myvec *= 23;
myvec /= 4;
myvec = vec(3, 1)*23;
```
###### Methods
---
```C++
vec& rotate      (float degrees)             // Rotate around (0, 0)
vec& rotate      (float degrees, vec origin)
float distance   ()                          // Distance from (0, 0)
float distance   (vec to)
float manhattan  ()                          // Pretty much a much much faster distance formula.
float manhattan  (vec to)                    // Use frequently where precise details are not needed.
float angle      ()                          // Get angle from (1, 0)
vec& normalize   ()
vec& floor       ()

// Example 1
vec myvec(1, 0);
myvec.rotate(90);
// myvec should be (0, 1) now

// Example 2
vec myvec(0, 1);
vec origin(3, 2);
float distance = myvec.distance(origin);
```

## Entities
The "entity" type is just a pointer to the entity that is stored in the engine itself. So the entity will not be deleted when the object goes out of scope since the object does not _own_ the entity (Probably too convoluted but whatever).

```C++
// Heres an illistration
entity guy1 = add_character("texturething");
entity guy2 = guy1;      // guy2 does not copy guy1.
                         // guy2 now just points to the same entity as guy1. So...
                         
set_position(guy1)       // both these functions...
set_position(guy2)       // modify the same entity.
```

Entities come in 2 different flavors: 
_plain'ol entities_ (pretty much just a sprite trying to look pretty) and _characters_ (pretty much just a sprite but more pretty).

###### Creation
---
```c++
entity add_entity    (string texture)
entity add_entity    (string texture, string atlas)
entity add_character (string texture)

entity get_player(); // Get entity of player (FYI, this is a character)

// Example
entity guy = add_character("texturething");
entity player = get_player();
```

###### Manipulation
---
If you have experience in OOP, you might have thought: "Why not make these functions methods of the entity object and take advantage of the oop already in angelscript (entity.set_position)?"

Your answer: I did this simply to be more readable and consistent. When reading over your code you first see the general operation(set/get/start/etc..) and then what data it's modifing(position/color/et...) then the entity that contains that data. So just by reading the left side of your code, you can get the basic idea of what it is doing. Thought I'd just clarify.

```c++
vec  set_position     (entity, vec to)
vec  get_position     (entity, vec to)
void set_color        (entity, int R, int G, int B, int A) // Values are ranged 0-255
void set_animation    (entity, string atlas)
void set_anchor       (entity, anchor::/*topleft, center... etc*/)
void start_animation  (entity)
void stop_animation   (entity)
void set_rotation     (entity, float degrees)

// Characters only
void set_direction    (entity, direction::/*left, right... etc*/)
void set_direction    (entity, vec target)
void set_cycle        (entity, string name)

// Example 1
entity guy = add_character("texturething");
set_position(guy, vec(4, 2));
set_direction(guy, direction::up);

// Example 2 (Anchor)
// The anchor is the location on the sprite that
// connects to the center point of the entity.
set_anchor(guy, anchor::bottom); // The sprite will be placed above the
                                 // the center.
```
## Narrative

All the following open the narrative box and display text but each with a different behavior. A lot of these are quite self-explanatory.
After you are done with the dialogue, remember to call ```narrative::end()```. This unlocks the player and closes the box.

```c++
void say      (string message)
void fsay     (string message) // Dont wait for key
```
```c++
void append   (string message)
void fappend  (string message) // Dont wait for key
```
```c++
void newline  (string message)
void fnewline (string message) // Dont wait for key

void nl       (string message) // Shortened
void fnl      (string message)
```
```c++
void keywait  ()
```
```c++
void wait     (float seconds)
void nwait    (float seconds) // Wait with narrative animations (speakers, expressions... etc)
```

```c++
option select (string first_option, string second_option)

// Example
option sel = select("Yes", "no");
if (sel == option::first)
    ...
else
    ...
```

## Final tips
**CTRL + R restarts the scene.** I little buggy at times but it is very useful when you are writing scene scripts.

**CTRL + E opens the editor display.** This gives you a convenient tool that displays the current tile your mouse is located at so you can visually pinpoint the location to position things at.

**Separate things into functions often.** I personally think a function name is more effective than a comment.

**Naming/style consistency.** Don't get confused over what is what!

**Small scenes!** Big scenes are _hard_ to maintain. Keep things simple. Best idea is to allocate one scene per room.