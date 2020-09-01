	
Report post 
Posted 12 hours ago
Page is Under Construction, please be patient for the release

 

Originally written by @PrivateFlip, I have updated  it for modern versions of KSP.  Original thread is here:  https://forum.kerbalspaceprogram.com/index.php?/topic/35073-16-davon-throttle-control-systems-mod-v088/

 

Davon TC systems supply advanced throttle control capabilities. This includes but is not limited to separate, additional throttles to which individual engines can be slaved and several settings which modify the response of individual engines to throttle input. Allows saving of configuration in separate profile for use in multiple ships. Using technology of a bygone era it also supplies a very functional center thrust mode which adjusts the thrust of individual engines so as to balance asymmetrical or otherwise imbalanced craft and optionally supplies some throttle steering functionality.

Availability

Source code:https://github.com/linuxgurugamer/DavonTCsystemsMod
Download:https://github.com/linuxgurugamer/DavonTCsystemsMod/releases
License: GPLv2
zPOSIxs.png

 

As of now there are a also number of modes for individual engines. In addition to the Limit Thrust option already provided there is an Level Thrust option which has the engine level of at a certain percentage of its maximum thrust.   There is also an extra functionality to apply these modes to all engines of the similar model/type to save time.
The mod supplies four additional throttles to which individual engines can be slaved.
There is a center thrust mode which adjust individual engines so the Center of Thrust onto is aligned with the Center of Mass. This balances the thrust of a ship and should make asymmetrical ships more feasible.
The center thrust mode also supplies a throttle steering option. When throttle steering is enabled the center thrust mode also offsets the Center of Thrust based on input from controls and SAS. This allows steering of the vessel in combination with controls and stabilization of the vessel in combination with SAS
It is possible to save the configuration of engines and all settings in a profile for a vessel. The profile can be loaded again to other vessels of the same type.
Manual at the end of this post

A video by Scott Manley using the mod to attempt an engines only landing with a B9 Strugatsky.

 

 


Shuttle using the center thrust mode by SkyHook:

MsJOGPZ.png

 

Manual

Startup
Main window
Individual engine configuration
Center Thrust
Throttles
Creating a ship profile
#1 Startup

Add the part "differential thrust module" to your craft. You can find it under the control tab. It is unlocked with the "Specialized Control" tech tree node.

Before any of the functions of the module can be used it must be activated. The system is initiated by clicking the TC icon in the toolbar or by right clicking on the part and selecting "TC systems".

The module does make a backup of the configuration of the individual engine every ten seconds. When the module is reactivated at a later point, or when switching back to the vessel, it will automatically reload these settings to their respective engines and resume operations.

#2 main "Module" window

![Main Window](https://i.imgur.com/vlvXynb.png)

Activating the module will automatically open the main window. From this window you can acces a number of functions.

All normal: Returns all engines on the craft to normal operation.

Center thrust: This button opens the "Center Thrust" window. This feature allows you to have the module automatically adjust the output of individual engines to bring the Center of Thrust behind the Center of Mass. See paragraph 4.

Throttle 1-4: This button opens the throttle window. This window will give four additional throttles in the form of sliders. Engines can be slaved to these extra throttles, giving more sophisticated manual control over engines. See paragraph 5.

Profiles: See paragraph 6

Deactivate: This button deactivates the entire module. Note that this button is also the only way to completely deactivate the module. Clicking on the TC icon in the toolbar will only close any open windows but the module will keep on functioning.