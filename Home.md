<img alt="Card" src="https://i.imgur.com/iodPtfQ.png" width="100%">

**Rich Presence U • Manual** // Version: ``0.6``
1. [User Guide](#user-guide)  
1.1 [Additional Features](##additional-features)  
1.2 [Troubleshooting](##troubleshooting)  
3. [Developer Guide](#developer-guide)  
2.1 [Compiling](#compiling)  
2.2 [Overrides](#overrides)  

# User Guide

*This session is made to be consulted by any user.*

## Additional Features

### Themes

You can switch between **light** and **dark** theme by clicking on the 🔆 icon in the upper-left corner of the interface.

### Predefined details

You can change the content of predefined details (*Single Player, Multiplayer,* etc.) by editing the ``details.txt``.
> You can have **up to 9** predefined details.

##  Troubleshooting

### General solutions

The following steps can avoid/solve common problems regarding to the overall functionality of the application:

+ Go to the ``.zip`` file you downloaded containing the application, right-click on it and go to ``Properties``, check the ``Unblock`` box and click on the **apply** button, extract the game again and then, if possible, run it as **administrator**. This can solve problems regarding permissions.

+ Avoid storing the game and its files in directories with special characters in their names (E.g.: ``â,Ñ,ç,&.``). If you are still having trouble when starting the application, try moving it to the main drive, usually ``C\``.

+ If the application seems to go into infinite loads or is unable to connnect to the internet, it is likely that your system may be preventing the application from using certain features over the network, check your antivirus and firewall settings.


### Specific solutions

• **The application is open on the taskbar, but the window does not appear.**
> Right click on the Rich Presence U icon visible in the taskbar and then select **maximize**, the window should appear on your main display again.

• **I updated Rich Presence U, but the app is crashing when I try to start it.**
> Close Rich Presence U, open you file explorer, in the address bar type: ``%localappdata%\RPC_U``, go to that directory and  delete all existing files, then open Rich Presence U again. 

# Developer Guide

*This section is made specifically for developers and people who are interested in modifying the application.*

## Compiling

In order to compile the graphical user interface you will need:

- *GameMaker Studio 2 - Runtime v2.3.0.401*.
	1. Download the repository.
	2. Open ``/Project/RPC_U.yyp`` as a project.
	3. Go into **Build** > **Create Executable**.

>  For information on how rich presence works and how to use its features, see the official [documentation](https://discord.com/developers/docs/rich-presence/how-to) provided by Discord.

## Overrides

### Client redirection

If you have a repository with your own icons and you want to use them with Rich Presence U without the need of compiling the source code again, you can create a new file in the same directory as the application named ``NETWORK.cfg`` with the following content:

```ini
[URLS]
wiiu = "X"
```

**X** is where the URL of the new repository goes, keep in mind that it must follow the same directory structure as the default one (which you can see [here](https://github.com/MarioSilvaGH/Rich-Presence-U/tree/master/Assets/WiiU), this is also the default URL) with files and folders following the same name.

> **Note:** This example overrides the default client for the Wii U, if you want to use it again just remove the ``REDIRECT.cfg`` from the application directory.