Triggered when using the Technology Broker to unlock new purchasable technology.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.brokertype}*  - The technology broker's type (e.g. "Human")

  - *{event.commodities}*  - The commodities and quantities used in the crafting (as objects)

  - *{event.commodities[\<index\>].amount}*  - amount

  - *{event.commodities[\<index\>].commodity}*  - localized commodity name

  - *{event.items}*  - The items unlocked in the transaction (as objects)

  - *{event.items[\<index\>].ammoinclip}*  - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{event.items[\<index\>].ammoinhopper}*  - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{event.items[\<index\>].class}*  - numeric class of the module

  - *{event.items[\<index\>].clipcapacity}*  - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{event.items[\<index\>].enabled}*  - whether the module is enabled

  - *{event.items[\<index\>].engineerlevel}*  - the level of the engineering modification

  - *{event.items[\<index\>].engineerquality}*  - the percent quality of the engineering modification

  - *{event.items[\<index\>].grade}*  - letter grade of the module

  - *{event.items[\<index\>].health}*  - the last reported health of the module, as a percentage

  - *{event.items[\<index\>].hoppercapacity}*  - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{event.items[\<index\>].hot}*  - whether the module is legally 'hot'

  - *{event.items[\<index\>].invariantName}*  - The invariant English name.

  - *{event.items[\<index\>].mercPrice}*  - the price paid for the module, in merc coins

  - *{event.items[\<index\>].modification}*  - the localized name of the engineering modification

  - *{event.items[\<index\>].modified}*  - whether the module has been modified

  - *{event.items[\<index\>].mount}*  - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{event.items[\<index\>].name}*  - The localized name.

  - *{event.items[\<index\>].position}*  - the position of the module in the `Modules` panel, sorted according to power usage

  - *{event.items[\<index\>].power}*  - the power consumption of the module, measured in MegaWatts (MW)

  - *{event.items[\<index\>].price}*  - the price paid for the module, in credits

  - *{event.items[\<index\>].priority}*  - the power priority of the module

  - *{event.items[\<index\>].value}*  - base value of the module, in credits

  - *{event.materials}*  - The materials and quantities used in the crafting (as objects)

  - *{event.materials[\<index\>].amount}*  - the amount

  - *{event.materials[\<index\>].category}*  - the material's localized category

  - *{event.materials[\<index\>].desired}*  - your desired amount

  - *{event.materials[\<index\>].material}*  - the material's localized name

  - *{event.materials[\<index\>].maximum}*  - your maximum amount

  - *{event.materials[\<index\>].minimum}*  - your minimum amount

  - *{event.materials[\<index\>].Rarity}*  - the material's rarity, as an object

  - *{event.materials[\<index\>].Rarity.invariantName}*  - The invariant English name.

  - *{event.materials[\<index\>].Rarity.level}*  - the level of the rarity (0 == Very common, 5 == Very rare)

  - *{event.materials[\<index\>].Rarity.name}*  - The localized name.


To respond to this event in VoiceAttack, create a command entitled ((EDDI technology broker)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI technology broker brokertype}* - The technology broker's type (e.g. "Human")

  - *{INT:EDDI technology broker commodities}* - The commodities and quantities used in the crafting (as objects)

  - *{INT:EDDI technology broker commodities \<index\> amount}* - amount

  - *{TXT:EDDI technology broker commodities \<index\> commodity}* - localized commodity name

  - *{INT:EDDI technology broker items}* - The items unlocked in the transaction (as objects)

  - *{INT:EDDI technology broker items \<index\> ammoinclip}* - only for weapons, this defines the amount of ammunition present in the clip during the last `Loadout` event

  - *{INT:EDDI technology broker items \<index\> ammoinhopper}* - only for weapons, this defines the amount of ammunition present in the hopper during the last `Loadout` event

  - *{INT:EDDI technology broker items \<index\> class}* - numeric class of the module

  - *{INT:EDDI technology broker items \<index\> clipcapacity}* - only for weapons, this defines the maximum amount of ammunition the clip can hold

  - *{BOOL:EDDI technology broker items \<index\> enabled}* - whether the module is enabled

  - *{INT:EDDI technology broker items \<index\> engineerlevel}* - the level of the engineering modification

  - *{DEC:EDDI technology broker items \<index\> engineerquality}* - the percent quality of the engineering modification

  - *{TXT:EDDI technology broker items \<index\> grade}* - letter grade of the module

  - *{DEC:EDDI technology broker items \<index\> health}* - the last reported health of the module, as a percentage

  - *{INT:EDDI technology broker items \<index\> hoppercapacity}* - only for weapons, this defines the maximum amount of ammunition the hopper can store

  - *{BOOL:EDDI technology broker items \<index\> hot}* - whether the module is legally 'hot'

  - *{TXT:EDDI technology broker items \<index\> invariant name}* - The invariant English name.

  - *{DEC:EDDI technology broker items \<index\> merc price}* - the price paid for the module, in merc coins

  - *{TXT:EDDI technology broker items \<index\> modification}* - the localized name of the engineering modification

  - *{BOOL:EDDI technology broker items \<index\> modified}* - whether the module has been modified

  - *{TXT:EDDI technology broker items \<index\> mount}* - only for weapons, this defines the type of mount (fixed, gimballed, turreted)

  - *{TXT:EDDI technology broker items \<index\> name}* - The localized name.

  - *{INT:EDDI technology broker items \<index\> position}* - the position of the module in the `Modules` panel, sorted according to power usage

  - *{DEC:EDDI technology broker items \<index\> power}* - the power consumption of the module, measured in MegaWatts (MW)

  - *{DEC:EDDI technology broker items \<index\> price}* - the price paid for the module, in credits

  - *{INT:EDDI technology broker items \<index\> priority}* - the power priority of the module

  - *{DEC:EDDI technology broker items \<index\> value}* - base value of the module, in credits

  - *{INT:EDDI technology broker materials}* - The materials and quantities used in the crafting (as objects)

  - *{INT:EDDI technology broker materials \<index\> amount}* - the amount

  - *{TXT:EDDI technology broker materials \<index\> category}* - the material's localized category

  - *{INT:EDDI technology broker materials \<index\> desired}* - your desired amount

  - *{TXT:EDDI technology broker materials \<index\> material}* - the material's localized name

  - *{INT:EDDI technology broker materials \<index\> maximum}* - your maximum amount

  - *{INT:EDDI technology broker materials \<index\> minimum}* - your minimum amount

  - *{TXT:EDDI technology broker materials \<index\> rarity invariant name}* - The invariant English name.

  - *{INT:EDDI technology broker materials \<index\> rarity level}* - the level of the rarity (0 == Very common, 5 == Very rare)

  - *{TXT:EDDI technology broker materials \<index\> rarity name}* - The localized name.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

