Open your installation of Visual Studio.


Start a new project, and select "Class Library (.NET Framework) by using the search bar"


Name the solution whatever you want, but target the most recent version of the .NET framework, for me, thats 4.7.2
If you dont have the .NET framework, install it from microsoft's site.


Once youre in, rename your class to whatever you want.


Right click "references" on the right bar and select "Add Reference"
hit browse and add references to
from /BepInEx/core/:
    BepInEx.dll 

from /BepInEx/plugins/CrawlAPI/:
    CrawlAPI.dll
    MMHOOK_Assembly-CSharp.dll

from /Crawl_Data/Managed/:
    Assembly-CSharp.dll
    UnityEngine.dll
    ex2D.Runtime.dll


Now youre ready to start coding your mod.

add `using BepInEx` to the top of your script.
add `using CrawlAPI` to the top of your script.

add `[BepInPlugin("org.yourname.plugins.yourmod", "ExampleMod", "1.0.0.0")]` above your `public class`

add `:BaseUnityPlugin` to the end of your public class, for me, that looks like
```c#
public class ExampleMod : BaseUnityPlugin
```

remove the default method and replace it with 

```c#
void Awake(){

}
```

which will call when the game is starting up


if you want to make your own deity to add your monsters (or existing monsters), make a new custom deity by using 

```c#
CustomDeity myCustomDeity = new CustomDeity();
```

This creates an entirely blank deity with nothing in it, lets change that by 

```c#
myCustomDeity.SetToDefaults();
```

which turns your deity into a copy of the first deity in the game.

from here, you can change its display name, description, just by changing the m_ variables found inside it.

```c#
myCustomDeity.m_name = "Greg";
```

Next, you want to add your own custom monsters. To do this, make a new custom monster using 

```c#
CustomMonster myCustomMonster = new CustomMonster();
```

we'll do the same thing to set it to some known working values

```c#
myCustomMonster.SetToDefaults();
```

this sets our monster to function and look like a ghoul, but it has all of its evolves set to gnomes.

editing monster values is a lot more complicated, but you can pretty easily change basic values like m_botTargetChance to discourage bots from targeting you. I will have examples on how to modify attacks and appearances later, but there is an example in the tutorial source file where I replace the idle animation of a custom monster with a custom sprite.

Next, we need to add our monster to one of 3 monster slots that every deity has. the game randomly picks between these when you turn into a monster.

```c#
myCustomDeity.AddMonster(myCustomMonster,0);
```

The number at the end is the slot that you are adding your monster to.

This also works on deities already in the game, so you can call

```c#
SystemDeity.GetDeity(3).AddMonster(myCustomMonster,0);
```

which will override existing monster slots.

last but not least, we need to add our deity to the selection menu. (you dont need to do this if youre adding directly to a deity ingame)

```c#
DeityAPI.AddDeity(myCustomDeity);
```

build your plugin using ctrl+b, make a new folder called whatever in Crawl/BepInEx/plugins/, then drop your dlls in that folder.

start up your game 
