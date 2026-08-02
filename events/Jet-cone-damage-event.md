Triggered in normal space when passing through the jet cone from a white dwarf or neutron star causes damage to a ship module.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.module}*  - the module that was damaged (this is a module object)

  - *{event.module.ammoinclip}*  - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{event.module.ammoinhopper}*  - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{event.module.class}*  - numeric class of the module

  - *{event.module.clipcapacity}*  - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{event.module.enabled}*  - whether the module is enabled

  - *{event.module.engineerlevel}*  - the level of the engineering modification

  - *{event.module.engineerquality}*  - the percent quality of the engineering modification

  - *{event.module.grade}*  - letter grade of the module

  - *{event.module.health}*  - the last reported health of the module, as a percentage

  - *{event.module.hoppercapacity}*  - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{event.module.hot}*  - whether the module is legally 'hot'

  - *{event.module.invariantName}*  - The invariant English name.

  - *{event.module.mercPrice}*  - the price paid for the module, in merc coins

  - *{event.module.modification}*  - the localized name of the engineering modification

  - *{event.module.modified}*  - whether the module has been modified

  - *{event.module.mount}*  - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{event.module.name}*  - The localized name.

  - *{event.module.position}*  - the position of the module in the `Modules` panel, sorted according to power usage

  - *{event.module.power}*  - the power consumption of the module, measured in MegaWatts (MW)

  - *{event.module.price}*  - the price paid for the module, in credits

  - *{event.module.priority}*  - the power priority of the module

  - *{event.module.value}*  - base value of the module, in credits

  - *{event.modulename}*  - the name of the module that was damaged


To respond to this event in VoiceAttack, create a command entitled ((EDDI jet cone damage)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI jet cone damage module ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI jet cone damage module ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI jet cone damage module class}* - numeric class of the module

  - *{INT:EDDI jet cone damage module clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI jet cone damage module enabled}* - whether the module is enabled

  - *{INT:EDDI jet cone damage module engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI jet cone damage module engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI jet cone damage module grade}* - letter grade of the module

  - *{DEC:EDDI jet cone damage module health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI jet cone damage module hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI jet cone damage module hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI jet cone damage module invariant name}* - The invariant English name.

  - *{DEC:EDDI jet cone damage module merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI jet cone damage module modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI jet cone damage module modified}* - whether the module has been modified

  - *{TXT:EDDI jet cone damage module mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI jet cone damage module name}* - The localized name.

  - *{INT:EDDI jet cone damage module position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI jet cone damage module power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI jet cone damage module price}* - the price paid for the module, in credits

  - *{INT:EDDI jet cone damage module priority}* - the power priority of the module

  - *{DEC:EDDI jet cone damage module value}* - base value of the module, in credits

  - *{TXT:EDDI jet cone damage modulename}* - the name of the module that was damaged


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

