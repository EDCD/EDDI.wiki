Triggered when you store multiple modules.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.modules}*  - The stored modules (as objects)

  - *{event.modules[\<index\>].ammoinclip}*  - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{event.modules[\<index\>].ammoinhopper}*  - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{event.modules[\<index\>].class}*  - numeric class of the module

  - *{event.modules[\<index\>].clipcapacity}*  - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{event.modules[\<index\>].enabled}*  - whether the module is enabled

  - *{event.modules[\<index\>].engineerlevel}*  - the level of the engineering modification

  - *{event.modules[\<index\>].engineerquality}*  - the percent quality of the engineering modification

  - *{event.modules[\<index\>].grade}*  - letter grade of the module

  - *{event.modules[\<index\>].health}*  - the last reported health of the module, as a percentage

  - *{event.modules[\<index\>].hoppercapacity}*  - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{event.modules[\<index\>].hot}*  - whether the module is legally 'hot'

  - *{event.modules[\<index\>].invariantName}*  - The invariant English name.

  - *{event.modules[\<index\>].mercPrice}*  - the price paid for the module, in merc coins

  - *{event.modules[\<index\>].modification}*  - the localized name of the engineering modification

  - *{event.modules[\<index\>].modified}*  - whether the module has been modified

  - *{event.modules[\<index\>].mount}*  - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{event.modules[\<index\>].name}*  - The localized name.

  - *{event.modules[\<index\>].position}*  - the position of the module in the `Modules` panel, sorted according to power usage

  - *{event.modules[\<index\>].power}*  - the power consumption of the module, measured in MegaWatts (MW)

  - *{event.modules[\<index\>].price}*  - the price paid for the module, in credits

  - *{event.modules[\<index\>].priority}*  - the power priority of the module

  - *{event.modules[\<index\>].value}*  - base value of the module, in credits

  - *{event.ship}*  - The ship from which the modules were stored

  - *{event.shipid}*  - The ID of the ship from which the module were stored

  - *{event.slots}*  - The outfitting slots

  - *{event.slots[\<index\>]}* 


To respond to this event in VoiceAttack, create a command entitled ((EDDI modules stored)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI modules stored modules}* - The stored modules (as objects)

  - *{INT:EDDI modules stored modules \<index\> ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI modules stored modules \<index\> ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI modules stored modules \<index\> class}* - numeric class of the module

  - *{INT:EDDI modules stored modules \<index\> clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI modules stored modules \<index\> enabled}* - whether the module is enabled

  - *{INT:EDDI modules stored modules \<index\> engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI modules stored modules \<index\> engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI modules stored modules \<index\> grade}* - letter grade of the module

  - *{DEC:EDDI modules stored modules \<index\> health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI modules stored modules \<index\> hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI modules stored modules \<index\> hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI modules stored modules \<index\> invariant name}* - The invariant English name.

  - *{DEC:EDDI modules stored modules \<index\> merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI modules stored modules \<index\> modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI modules stored modules \<index\> modified}* - whether the module has been modified

  - *{TXT:EDDI modules stored modules \<index\> mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI modules stored modules \<index\> name}* - The localized name.

  - *{INT:EDDI modules stored modules \<index\> position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI modules stored modules \<index\> power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI modules stored modules \<index\> price}* - the price paid for the module, in credits

  - *{INT:EDDI modules stored modules \<index\> priority}* - the power priority of the module

  - *{DEC:EDDI modules stored modules \<index\> value}* - base value of the module, in credits

  - *{TXT:EDDI modules stored ship}* - The ship from which the modules were stored

  - *{INT:EDDI modules stored shipid}* - The ID of the ship from which the module were stored

  - *{INT:EDDI modules stored slots}* - The outfitting slots

  - *{TXT:EDDI modules stored slots \<index\>}*


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

