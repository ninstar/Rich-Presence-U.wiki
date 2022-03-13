<img alt="Banner" src="https://i.imgur.com/7aBxqih.png" width="100%">

**Rich Presence U • Manual**

1. [User Guide](#user-guide)  
1.1 [Troubleshooting](#troubleshooting)  
2. [Developer Guide](#developer-guide)  
2.1 [Compiling](#compiling)  
2.2 [Overrides](#overrides)  

# User Guide

*This section is made to be consulted by any user.*

##  Troubleshooting

### General solutions

The following steps can avoid/solve common problems regarding the overall functionality of the application:

+ Go to the ``.zip`` file you downloaded containing the application, right-click on it and go to ``Properties``, check the ``Unblock`` box and click on the **apply** button, extract the application again and then, if possible, run it as **administrator**. This can solve problems regarding permissions.

+ Avoid storing the application and its files in directories with special characters in their names (E.g.: ``â,Ñ,ç,&.``). If you are still having trouble when starting the application, try moving it to the main drive, usually ``C\``.

+ If the application seems to be stuck loading for too long or is unable to connnect to the internet, it is likely that your system may be preventing the application from using certain features over the network, check your antivirus and firewall settings.

### Specific solutions

• **The application is open on the taskbar, but the window does not appear.**
> Right click on the Rich Presence U icon visible in the taskbar and then select **maximize**, the window should appear on your main display again.

• **I updated Rich Presence U, but the app is crashing when I try to start it.**
> Close the application, open you file explorer, in the address bar type: ``%appdata%\RichPresenceU``, go to this directory and delete all existing files, then open Rich Presence U again. 

• **My Discord profile doesn't show up in the application and I am unable to set my status.**
> If it is taking too long or a error message appears, click the icon in the upper left corner to try a manual recconection. If that doesn't work, close the application and wait a few minutes before trying again.

# Developer Guide

*This section is made specifically for developers and people who are interested in modifying the application.*

## Compiling

In order to compile the graphical user interface you will need:

- *GameMaker Studio 2 - Runtime v2.3.3.432*.
	1. Download the repository.
	2. Open ``/Project/RichPresenceU.yyp`` as a project.
	3. Go into **Build** > **Create Executable**.

>  For information on how rich presence works and how to use its features, see the official [documentation](https://discord.com/developers/docs/rich-presence/how-to) provided by Discord.

## Overrides

### Database redirection

You can redirect the default database by replacing the first link in the ``database.ini`` with your own.

Your database link should point to a file structured [like this one](https://github.com/ninstar/Rich-Presence-U/blob/master/DATABASE.cfg).

> This file contains all references to .csv files with **titles** for all regions and the **client** ids of the applications where icons are hosted.

For information on how the database is set, see [Rich-Presence-U-DB](https://github.com/ninstar/Rich-Presence-U-DB).