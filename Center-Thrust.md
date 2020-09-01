![Center Thrust](https://i.imgur.com/3JGLChL.png)

This mode alters the thrust of individual engines to provide a centered thrust to an otherwise unbalanced craft. Although the mode can be used to successfully balance the thrust with a wide variety of vessels you do need some background information for its correct operation and you should read this section in full.

The center thrust window can be opened by right clicking on the part and selecting and selecting "TC systems" and then clicking the Center thrust mode button. This opens the center thrust config window. (The main "Module" window can be closed if desired.)

The "Center Thrust" window presents a number of options.

* Designated/All: This toggle determines whether the center thrust mode uses all engines to center the thrust or only designated engines. See paragraph 3 on how to designate an engine to center thrust mode.

* Off/On: Toggles the center thrust mode on and off. When turned on all or a number of engines, depending on whether the mode is set to Designated or All, will be set to center thrust mode. (After turning on the center thrust mode the "Center Thrust" window can itself be closed if desired.)

* Direction: This option opens the "Direction" window. If your engines are facing in another direction then backward in relation to the command module the ship is currently controlled from, you should first try to select another command module or docking port. If this is not possible you can use the this window to select the direction the engines are facing in relation to the command module.

This mode makes incremental adjustments to individual engines to over time move the Center of Thrust onto the Center of Mass. In the current version these adjustments are done fast enough to give a near instant corrections when necessary

The center thrust mode assumes all active engines are facing the same direction. This might cause issues in certain VTOL designs which have separate engines for vertical and forward movement. For these specific situations the engines facing other directions should be set to "ignore"; this will cause these engines to be ignored in Center of Thrust calculations.

For VTOL designs Diazo's Automated Vertical Velocity and Altitude Control can be use alongside this mod. It requires the vertical engines to be slaved to the main throttle. This mod can be used to automatically control the main throttle to have the VTOL craft to maintain a hover, or a gradual ascend or descend.

* Throttle Steering: When this option is enabled the center thrust mode will offset the center of thrust based on input from the controls and SAS. It will also be used by SAS to stabilize the craft.

The exact amount of torque supplied can be set. The resulting torque will linearly scale with the size of the input. This allows precise control when used in combination with joystick. When used in combination with SAS this will result in a smooth and constant engine output.

The possible torque of throttle steering will in many cases be far greater than what can be supplied by other forms of control.

The default torque value is relatively low, but when the torque is set sufficiently high it can be used in combination with SAS to balance the thrust in response to drag for large unsymmetrical crafts. This is something which the center thrust functionality alone could not do because it does not compensate for drag and drag forces on unsymmetrical vessels are often to strong to compensate by conventional controls. When using the throttle steering in in combination with SAS, monitor KSP's control indicators in the lower left of the screen. When any of the these indicators nearing their maximum it is an indication the current torque setting is too low to compensate for drag forces.

