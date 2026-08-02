Triggered when you repair your ship.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.items}*  - The non-module items repaired (e.g. 'All', 'Ship Integrity', 'Hull', 'Paint')

  - *{event.items[\<index\>]}* 

  - *{event.modules}*  - Module objects representing module items repaired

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

  - *{event.price}*  - The price of the repair


To respond to this event in VoiceAttack, create a command entitled ((EDDI ship repaired)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI ship repaired items}* - The non-module items repaired (e.g. 'All', 'Ship Integrity', 'Hull', 'Paint')

  - *{TXT:EDDI ship repaired items \<index\>}*

  - *{INT:EDDI ship repaired modules}* - Module objects representing module items repaired

  - *{INT:EDDI ship repaired modules \<index\> ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI ship repaired modules \<index\> ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI ship repaired modules \<index\> class}* - numeric class of the module

  - *{INT:EDDI ship repaired modules \<index\> clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI ship repaired modules \<index\> enabled}* - whether the module is enabled

  - *{INT:EDDI ship repaired modules \<index\> engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI ship repaired modules \<index\> engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI ship repaired modules \<index\> grade}* - letter grade of the module

  - *{DEC:EDDI ship repaired modules \<index\> health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI ship repaired modules \<index\> hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI ship repaired modules \<index\> hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI ship repaired modules \<index\> invariant name}* - The invariant English name.

  - *{DEC:EDDI ship repaired modules \<index\> merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI ship repaired modules \<index\> modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI ship repaired modules \<index\> modified}* - whether the module has been modified

  - *{TXT:EDDI ship repaired modules \<index\> mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI ship repaired modules \<index\> name}* - The localized name.

  - *{INT:EDDI ship repaired modules \<index\> position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI ship repaired modules \<index\> power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI ship repaired modules \<index\> price}* - the price paid for the module, in credits

  - *{INT:EDDI ship repaired modules \<index\> priority}* - the power priority of the module

  - *{DEC:EDDI ship repaired modules \<index\> value}* - base value of the module, in credits

  - *{DEC:EDDI ship repaired price}* - The price of the repair


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

