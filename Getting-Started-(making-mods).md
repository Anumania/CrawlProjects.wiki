Open your installation of Visual Studio.


Start a new project, and select "Class Library (.NET Framework) by using the search bar"


Name the solution whatever you want, but target .NET Framework 3.5.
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

add `[BepInPlugin("org.anumania.plugins.yourmod", "ExampleMod", "1.0.0.0")]` above your `public class`

if you want to make your own deity to add your monsters (or existing monsters), make a new custom deity by using 

