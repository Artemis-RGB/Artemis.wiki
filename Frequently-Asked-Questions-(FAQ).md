### The main window isn't showing
It's probably in the system tray (near your clock).

Besides that you might be missing [Visual C++ Redistributable for Visual Studio 2012 Update 4 64 bit](https://www.microsoft.com/en-au/download/confirmation.aspx?id=30679), it's required for some API's we use.

### Logitech support does not work
Try installing Microsoft Visual C++ 2012 Redistributable (x64) version **11.0.61030.0**
https://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x64.exe

And Microsoft Visual C++ 2015 Redistributable (x64) version **14.0.24215**
https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe

### My custom G810 profiles have gone missing since 1.4.0.0
This is because the G810 and G910 no longer share the same profiles (with Logitech's new SDK the G910 now has more LEDs)

To get your old profiles back you can import them from the editor using the # **import profile** button. They are stored in:

`<User folder>\Documents\Artemis\profiles\logitech-g910\<Module name>`

Artemis will give a warning saying the profiles aren't meant for the G810 but they will work just fine.


### What does this program do?
Artemis has two modes of operation.
 * Create effects on RGB keyboards that visualize audio or key presses.
 * Provide 3rd party support for several games, displaying certain in game values on your keyboard.

### Something doesn't seem to be working right, what should I do?
If you're running into any issues please create a new issue on GitHub. If you're getting an error message, please copy it to your clipboard and include it. Any details/screenshots will help as well.

### How does the program know what's happening ingame, isn't this like cheating?
For online games, the way we read in game values is generally by means provided by the game developers, with the exception of Rocket League. So it can't be considered cheating. 

For offline games it doesn't matter, so we just use whatever is easiest for that game (mods, memory reading etc.)

### What about Rocket League, then?
Rocket League currently doesn't really provide a way to get ingame values, so we use memory reading for that.
Using this hasn't gotten me banned, but it's still at your own risk. Employees at Psyonix have noted that this should not get you banned as you do not modify any game information.

I have reached out to Psyonix and they are looking to provide a better way and they are looking into this (no promises though!)

### Can the program disable itself when I'm not in any of the supported games?
Yes, just disable all the regular effects. Do note that overlays like Volume Display won't work either.

### Can I request support for a new game?
Of course, just make an issue on GitHub. However, do keep in mind that the game should have a way for us to read what's going on (League of Legends, for example, does not.) For single-player games this isn't as much of an issue. 

Also, we have to have access to the game.

### The Witcher module says I have a conflicting mod, what should I do?
[Please read the instructions over here](https://github.com/SpoinkyNL/Artemis/wiki/The-Witcher-3)

### What does the Generic device type do?
Generic devices are devices over which Artemis only has limited control. This includes most Logitech RGB gear because their SDK is very limited. You can create a generic layer and Artemis will colour all the generic devices according to that one layer. 

### The Overwatch profile doesn't work, what to do?
[Please read the instructions over here](https://github.com/SpoinkyNL/Artemis/wiki/Overwatch)