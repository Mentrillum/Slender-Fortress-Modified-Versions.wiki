As of 1.5.0, the tutorial became outdated to follow through, so this is a revised tutorial on how to install SF2 Modified using Sourcemod 1.9 and 1.10. This tutorial assumes you have Sourcemod 1.9 or 1.10 installed and you have a understanding on how to install plugins.

# **Installing the plugin:**

**Operating system**

So do you need Linux? Nope. The Windows build from our experiences is cross compatible with Linux, at the end of the day, the choice is up to you.

**Plugins and extensions**

Slender Fortress Modified requires plugins and extensions for it to run, most of which you can easily grab but some of these have multiple downloads due to outdated gamedata or inc files. Without any one of these, you are unable to compile SF2 Modified.

* [TF2 Attributes](https://github.com/FlaminSarge/tf2attributes)
* [TF2 Items](https://builds.limetech.io/?p=tf2items)
* [DHooks (Sourcemod 1.9 and 1.10](https://github.com/peace-maker/DHooks2/releases)
* [Sourcepawn Navmesh](https://github.com/Kenzzer/sourcepawn-navmesh)
* [Alternate download to Sourcepawn Navmesh (In case bosses crash the server when they try to move)](https://www.dropbox.com/s/v7a8psuqbpvln22/Sourcepawn%20Navmesh%20Alt.zip?dl=0)
* [Collision Hooks (Maintained gamedata)](https://www.dropbox.com/s/60t4rqsd5893qwh/Collisionhooks.zip?dl=0)
* [SteamWorks](https://users.alliedmods.net/~kyles/builds/SteamWorks/)
* [Send Proxy Manager (First pick up the INC file, then pick up the releases)](https://github.com/akowald/sendproxy)
* [More Colors](https://forums.alliedmods.net/showthread.php?t=185016)
* [Native Votes](https://github.com/powerlord/sourcemod-nativevotes)

**Plugin files**

The files for SF2 Modified can be found [here](https://www.dropbox.com/s/cg1qyyvs4z3oxct/SF2%20Modified%20Content.zip?dl=0). Extract all the files in the server files here, server name or location/tf2/tf/. If the system prompts you if you want to replace the files, go right ahead.

# **Custom content**

**Models, materials, and sounds**

Once you learn how to do this, you basically don't even have to come back here to learn how to install new content in the future. Again, a download of all of SF2 Modified files can be [here](https://www.dropbox.com/s/cg1qyyvs4z3oxct/SF2%20Modified%20Content.zip?dl=0). On the screenshot you should take the highlighted items and drag and drop them to the server files, which can look similar to the second screenshot (Just make sure not to drag and drop each file into the highlighted items).

![Screenshot (190)](https://user-images.githubusercontent.com/42941613/84802332-4df40300-afb5-11ea-928d-773d24621186.png)

![Screenshot (189)](https://user-images.githubusercontent.com/42941613/84802393-67954a80-afb5-11ea-8609-cfacc4d90768.png)

**Maps**

The same process can be applied to maps, but each bsp and nav file must be moved into the maps folder, all maps must require a nav file otherwise no bosses nor proxies can spawn

# **Server preparation**

Its no secret that after you get the content put down, you have to do some minor configurations before you push your server out to the public. A documentation of all commands and variables can be found here. Each command or variable can be put into the server.cfg located in cfg/server.cfg.

When it comes to nominating or going to next maps, a specific txt file must be created called mapcycle_sf2.txt. Create a txt file in tf2/tf and name it mapcycle_sf2. Inside of the txt file, you should place down all map names that you want to be selected by their exact name on each line. If for some reason a single error is present, that map will not load.

To get this file to load, go back to the server.cfg and see if there is a command called mapcyclefile, if there is, then simply input mapcycle_sf2.txt as the value, otherwise you should input this line of code into the config file.

`mapcyclefile mapcycle_sf2.txt`

If all goes well, you should be done with the map cycle, just be sure to open the txt file whenever you want to add new maps.

As stated before, make sure each map has a designated .nav file, which Sourcepawn Navmesh can read off of, allowing bosses to move, proxies to spawn, and do other commands using the NAV file. Both the BSP and NAV files must all be found inside of tf2/tf/maps.

One last thing you can do is go into the server.cfg and punch in 2 commands.
```
tv_enable 1
tv_name "SlenderTV" //Name this whatever you want
```

This will allow the boss name to show in the kill feed, its optional, but just about every SF2 Modified server uses this function, so consider giving it a shot.

# **Hyper Snatcher**
In the download, you might notice a config file named hypersnatcherboss.cfg, well thats because in the recent build, its not added to the main profiles list. To add him on the core pack since Hyper Snatcher is required for one of the special rounds, open the config file, copy everything inside of it, once copied, locate the profiles.cfg located in tf2/tf/addons/sourcemod/configs/sf2/, open the profiles.cfg file and paste the config just above Slenderman but below the first curly bracket. You don't need to put it above Slenderman, but these screenshots show you how its done.

![shot1](https://user-images.githubusercontent.com/42941613/85055579-9dbc0100-b152-11ea-8f60-b622b9fd25c2.jpg)

![shot2](https://user-images.githubusercontent.com/42941613/85055649-b9270c00-b152-11ea-8998-121fb7b69f32.jpg)

# **Conclusion**

If all goes well and bosses do not crash your server when they first spawn, you're basically done with setting up SF2 Modified. Now if you want to, you can add more plugins to your server, one plugin you for sure cannot have is RTD if the bat spell roll is enabled, if it is and players use it on the boss, the server will instantly crash. Also, the Stamm Health Regeneration plugin extension is never required for proxies and Boxing maps, as its simply too overpowered. Anti-Fall damage should not be used as not only can you hear ghosts take fall damage, but bosses with a fall damage type won't kill you.

You don't have to rely on public content yourself, you can actually make your own content yourself, a tutorial on how to make SF2 maps (Not maps in general) can be found here. Alternatively a tutorial for making bosses can be found here.

Have fun with the new version.

-Mentrillum