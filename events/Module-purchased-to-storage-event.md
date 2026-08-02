Triggered when you purchase and store a module without installing it on your ship.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.buymercprice}*  - The price of the module being purchased, in merc coin, when applicable

  - *{event.buymodule}*  - The module (object) purchased

  - *{event.buymodule.ammoinclip}*  - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{event.buymodule.ammoinhopper}*  - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{event.buymodule.class}*  - numeric class of the module

  - *{event.buymodule.clipcapacity}*  - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{event.buymodule.enabled}*  - whether the module is enabled

  - *{event.buymodule.engineerlevel}*  - the level of the engineering modification

  - *{event.buymodule.engineerquality}*  - the percent quality of the engineering modification

  - *{event.buymodule.grade}*  - letter grade of the module

  - *{event.buymodule.health}*  - the last reported health of the module, as a percentage

  - *{event.buymodule.hoppercapacity}*  - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{event.buymodule.hot}*  - whether the module is legally 'hot'

  - *{event.buymodule.invariantName}*  - The invariant English name.

  - *{event.buymodule.mercPrice}*  - the price paid for the module, in merc coins

  - *{event.buymodule.modification}*  - the localized name of the engineering modification

  - *{event.buymodule.modified}*  - whether the module has been modified

  - *{event.buymodule.mount}*  - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{event.buymodule.name}*  - The localized name.

  - *{event.buymodule.position}*  - the position of the module in the `Modules` panel, sorted according to power usage

  - *{event.buymodule.power}*  - the power consumption of the module, measured in MegaWatts (MW)

  - *{event.buymodule.price}*  - the price paid for the module, in credits

  - *{event.buymodule.priority}*  - the power priority of the module

  - *{event.buymodule.value}*  - base value of the module, in credits

  - *{event.buyprice}*  - The price of the module being purchased, in credits


To respond to this event in VoiceAttack, create a command entitled ((EDDI module purchased to storage)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI module purchased to storage buymercprice}* - The price of the module being purchased, in merc coin, when applicable

  - *{INT:EDDI module purchased to storage buymodule ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI module purchased to storage buymodule ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI module purchased to storage buymodule class}* - numeric class of the module

  - *{INT:EDDI module purchased to storage buymodule clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI module purchased to storage buymodule enabled}* - whether the module is enabled

  - *{INT:EDDI module purchased to storage buymodule engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI module purchased to storage buymodule engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI module purchased to storage buymodule grade}* - letter grade of the module

  - *{DEC:EDDI module purchased to storage buymodule health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI module purchased to storage buymodule hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI module purchased to storage buymodule hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI module purchased to storage buymodule invariant name}* - The invariant English name.

  - *{DEC:EDDI module purchased to storage buymodule merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI module purchased to storage buymodule modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI module purchased to storage buymodule modified}* - whether the module has been modified

  - *{TXT:EDDI module purchased to storage buymodule mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI module purchased to storage buymodule name}* - The localized name.

  - *{INT:EDDI module purchased to storage buymodule position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI module purchased to storage buymodule power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI module purchased to storage buymodule price}* - the price paid for the module, in credits

  - *{INT:EDDI module purchased to storage buymodule priority}* - the power priority of the module

  - *{DEC:EDDI module purchased to storage buymodule value}* - base value of the module, in credits

  - *{DEC:EDDI module purchased to storage buyprice}* - The price of the module being purchased, in credits


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

