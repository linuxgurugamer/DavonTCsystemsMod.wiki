![Engine config](https://i.imgur.com/BLaSV10.png)

After activation each engine will have a number of additional settings. These settings have been integrated into the right click menu of the engine. From top to bottom.

* Thrust Limit: This setting is present in the stock game. This setting will have the engine operate at a percentage of the requested thrust.

* Level Thrust: This setting will level off the thrust when the engine output reaches the set percentage of the maximum thrust. For example: if this is set at 50% of an engine with a maximum thrust of 150 kN, the engine will operate normally up until 75 kn, above this level the engine will however hold at this thrust.

* Throttle: This setting allows you to select the throttle which should control this engine. 0 is the stock throttle while 1 through 4 correspond to the extra throttles this mod supplies. See parahraph 5 for further information.

* Center Thrust: This toggle will determines the center thrust mode for the engine. It has three settings:

> * available: the default setting. In this setting the engine is available for center thrust mode corrections.

> * designated: In this setting the engine is designated as a center thrust engine. If the center thrust mode is set to only make use of designated engines, see paragraph 4, only these engines will be adjusted to center the thrust.

> * ignore: Engines set to this setting will not be taken into account in center of thrust calculations. This should only be used for engines facing in altogether different directions. This might be the case in certain VTOL designs.

* net: This setting can toggled between connected and isolated. When set to 'Isolated' the engine will prevent the engine from being affected by the differential thrust module, additional throttles or other engines. By default this setting is set to 'Connected'.

* Sync all: Copies the settings of this engine to all engines of the same model. (unless these other engines are set to Isolated)