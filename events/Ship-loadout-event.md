Triggered when you obtain the loadout of your ship.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.compartments}*  - The compartments (objects) of the ship

  - *{event.compartments[\<index\>].module}*  - the module in the compartment, as an object

  - *{event.compartments[\<index\>].module.ammoinclip}*  - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{event.compartments[\<index\>].module.ammoinhopper}*  - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{event.compartments[\<index\>].module.class}*  - numeric class of the module

  - *{event.compartments[\<index\>].module.clipcapacity}*  - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{event.compartments[\<index\>].module.enabled}*  - whether the module is enabled

  - *{event.compartments[\<index\>].module.engineerlevel}*  - the level of the engineering modification

  - *{event.compartments[\<index\>].module.engineerquality}*  - the percent quality of the engineering modification

  - *{event.compartments[\<index\>].module.grade}*  - letter grade of the module

  - *{event.compartments[\<index\>].module.health}*  - the last reported health of the module, as a percentage

  - *{event.compartments[\<index\>].module.hoppercapacity}*  - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{event.compartments[\<index\>].module.hot}*  - whether the module is legally 'hot'

  - *{event.compartments[\<index\>].module.invariantName}*  - The invariant English name.

  - *{event.compartments[\<index\>].module.mercPrice}*  - the price paid for the module, in merc coins

  - *{event.compartments[\<index\>].module.modification}*  - the localized name of the engineering modification

  - *{event.compartments[\<index\>].module.modified}*  - whether the module has been modified

  - *{event.compartments[\<index\>].module.mount}*  - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{event.compartments[\<index\>].module.name}*  - The localized name.

  - *{event.compartments[\<index\>].module.position}*  - the position of the module in the `Modules` panel, sorted according to power usage

  - *{event.compartments[\<index\>].module.power}*  - the power consumption of the module, measured in MegaWatts (MW)

  - *{event.compartments[\<index\>].module.price}*  - the price paid for the module, in credits

  - *{event.compartments[\<index\>].module.priority}*  - the power priority of the module

  - *{event.compartments[\<index\>].module.value}*  - base value of the module, in credits

  - *{event.compartments[\<index\>].size}*  - the numeric size of the compartment, from 1 to 8

  - *{event.hardpoints}*  - The hardpoints (objects) of the ship

  - *{event.hardpoints[\<index\>].module}*  - the module in the hardpoint

  - *{event.hardpoints[\<index\>].module.ammoinclip}*  - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{event.hardpoints[\<index\>].module.ammoinhopper}*  - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{event.hardpoints[\<index\>].module.class}*  - numeric class of the module

  - *{event.hardpoints[\<index\>].module.clipcapacity}*  - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{event.hardpoints[\<index\>].module.enabled}*  - whether the module is enabled

  - *{event.hardpoints[\<index\>].module.engineerlevel}*  - the level of the engineering modification

  - *{event.hardpoints[\<index\>].module.engineerquality}*  - the percent quality of the engineering modification

  - *{event.hardpoints[\<index\>].module.grade}*  - letter grade of the module

  - *{event.hardpoints[\<index\>].module.health}*  - the last reported health of the module, as a percentage

  - *{event.hardpoints[\<index\>].module.hoppercapacity}*  - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{event.hardpoints[\<index\>].module.hot}*  - whether the module is legally 'hot'

  - *{event.hardpoints[\<index\>].module.invariantName}*  - The invariant English name.

  - *{event.hardpoints[\<index\>].module.mercPrice}*  - the price paid for the module, in merc coins

  - *{event.hardpoints[\<index\>].module.modification}*  - the localized name of the engineering modification

  - *{event.hardpoints[\<index\>].module.modified}*  - whether the module has been modified

  - *{event.hardpoints[\<index\>].module.mount}*  - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{event.hardpoints[\<index\>].module.name}*  - The localized name.

  - *{event.hardpoints[\<index\>].module.position}*  - the position of the module in the `Modules` panel, sorted according to power usage

  - *{event.hardpoints[\<index\>].module.power}*  - the power consumption of the module, measured in MegaWatts (MW)

  - *{event.hardpoints[\<index\>].module.price}*  - the price paid for the module, in credits

  - *{event.hardpoints[\<index\>].module.priority}*  - the power priority of the module

  - *{event.hardpoints[\<index\>].module.value}*  - base value of the module, in credits

  - *{event.hardpoints[\<index\>].size}*  - the numeric size of the hardpoint, from 0 (utility) to 4 (huge)

  - *{event.hot}*  - True if the ship is `hot`

  - *{event.hullhealth}*  - The health of the ship's hull

  - *{event.hullvalue}*  - The value of the ship's hull (less modules)

  - *{event.maxjumprange}*  - The max unlaiden jump range of the ship

  - *{event.modulesvalue}*  - The value of the ship's modules (less hull)

  - *{event.optimalmass}*  - The optimal mass value of the frame shift drive

  - *{event.paintjob}*  - The paintjob of the ship

  - *{event.rebuy}*  - The rebuy value of the ship

  - *{event.ship}*  - The ship model

  - *{event.shipid}*  - The ID of the ship

  - *{event.shipident}*  - The identification string of the ship

  - *{event.shipname}*  - The name of the ship

  - *{event.unladenmass}*  - The unladen mass of the ship

  - *{event.value}*  - The total value of the ship (hull + modules)


To respond to this event in VoiceAttack, create a command entitled ((EDDI ship loadout)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI ship loadout compartments}* - The compartments (objects) of the ship

  - *{INT:EDDI ship loadout compartments \<index\> module ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI ship loadout compartments \<index\> module ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI ship loadout compartments \<index\> module class}* - numeric class of the module

  - *{INT:EDDI ship loadout compartments \<index\> module clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI ship loadout compartments \<index\> module enabled}* - whether the module is enabled

  - *{INT:EDDI ship loadout compartments \<index\> module engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI ship loadout compartments \<index\> module engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI ship loadout compartments \<index\> module grade}* - letter grade of the module

  - *{DEC:EDDI ship loadout compartments \<index\> module health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI ship loadout compartments \<index\> module hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI ship loadout compartments \<index\> module hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI ship loadout compartments \<index\> module invariant name}* - The invariant English name.

  - *{DEC:EDDI ship loadout compartments \<index\> module merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI ship loadout compartments \<index\> module modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI ship loadout compartments \<index\> module modified}* - whether the module has been modified

  - *{TXT:EDDI ship loadout compartments \<index\> module mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI ship loadout compartments \<index\> module name}* - The localized name.

  - *{INT:EDDI ship loadout compartments \<index\> module position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI ship loadout compartments \<index\> module power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI ship loadout compartments \<index\> module price}* - the price paid for the module, in credits

  - *{INT:EDDI ship loadout compartments \<index\> module priority}* - the power priority of the module

  - *{DEC:EDDI ship loadout compartments \<index\> module value}* - base value of the module, in credits

  - *{INT:EDDI ship loadout compartments \<index\> size}* - the numeric size of the compartment, from 1 to 8

  - *{INT:EDDI ship loadout hardpoints}* - The hardpoints (objects) of the ship

  - *{INT:EDDI ship loadout hardpoints \<index\> module ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI ship loadout hardpoints \<index\> module ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI ship loadout hardpoints \<index\> module class}* - numeric class of the module

  - *{INT:EDDI ship loadout hardpoints \<index\> module clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI ship loadout hardpoints \<index\> module enabled}* - whether the module is enabled

  - *{INT:EDDI ship loadout hardpoints \<index\> module engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI ship loadout hardpoints \<index\> module engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI ship loadout hardpoints \<index\> module grade}* - letter grade of the module

  - *{DEC:EDDI ship loadout hardpoints \<index\> module health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI ship loadout hardpoints \<index\> module hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI ship loadout hardpoints \<index\> module hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI ship loadout hardpoints \<index\> module invariant name}* - The invariant English name.

  - *{DEC:EDDI ship loadout hardpoints \<index\> module merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI ship loadout hardpoints \<index\> module modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI ship loadout hardpoints \<index\> module modified}* - whether the module has been modified

  - *{TXT:EDDI ship loadout hardpoints \<index\> module mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI ship loadout hardpoints \<index\> module name}* - The localized name.

  - *{INT:EDDI ship loadout hardpoints \<index\> module position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI ship loadout hardpoints \<index\> module power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI ship loadout hardpoints \<index\> module price}* - the price paid for the module, in credits

  - *{INT:EDDI ship loadout hardpoints \<index\> module priority}* - the power priority of the module

  - *{DEC:EDDI ship loadout hardpoints \<index\> module value}* - base value of the module, in credits

  - *{INT:EDDI ship loadout hardpoints \<index\> size}* - the numeric size of the hardpoint, from 0 (utility) to 4 (huge)

  - *{BOOL:EDDI ship loadout hot}* - True if the ship is `hot`

  - *{DEC:EDDI ship loadout hullhealth}* - The health of the ship's hull

  - *{DEC:EDDI ship loadout hullvalue}* - The value of the ship's hull (less modules)

  - *{DEC:EDDI ship loadout maxjumprange}* - The max unlaiden jump range of the ship

  - *{DEC:EDDI ship loadout modulesvalue}* - The value of the ship's modules (less hull)

  - *{DEC:EDDI ship loadout optimalmass}* - The optimal mass value of the frame shift drive

  - *{TXT:EDDI ship loadout paintjob}* - The paintjob of the ship

  - *{DEC:EDDI ship loadout rebuy}* - The rebuy value of the ship

  - *{TXT:EDDI ship loadout ship}* - The ship model

  - *{INT:EDDI ship loadout shipid}* - The ID of the ship

  - *{TXT:EDDI ship loadout shipident}* - The identification string of the ship

  - *{TXT:EDDI ship loadout shipname}* - The name of the ship

  - *{DEC:EDDI ship loadout unladenmass}* - The unladen mass of the ship

  - *{DEC:EDDI ship loadout value}* - The total value of the ship (hull + modules)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

