Triggered when delivering items to a Search and Rescue contact.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The amount of the item recovered

  - *{event.commodity}*  - The commodity (object) recovered

  - *{event.commodity.avgprice}*  - The latest known average market price for the commodity

  - *{event.commodity.category}*  - the category of the commodity (e.g. Foods, Machinery, Technology)

  - *{event.commodity.Category}*  - the category of the commodity, as an object

  - *{event.commodity.Category.invariantName}*  - The invariant English name.

  - *{event.commodity.Category.name}*  - The localized name.

  - *{event.commodity.corrosive}*  - True if the commodity is known to be corrosive

  - *{event.commodity.invariantName}*  - The invariant English name.

  - *{event.commodity.name}*  - The localized name.

  - *{event.commodity.rare}*  - True if the commodity is a rare market commodity

  - *{event.localizedcommodityname}*  - The localized name of the commodity recovered

  - *{event.reward}*  - The monetary reward for completing the search and rescue


To respond to this event in VoiceAttack, create a command entitled ((EDDI search and rescue)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI search and rescue amount}* - The amount of the item recovered

  - *{DEC:EDDI search and rescue commodity avgprice}* - The latest known average market price for the commodity

  - *{TXT:EDDI search and rescue commodity category}* - the category of the commodity (e.g. Foods, Machinery, Technology)

  - *{TXT:EDDI search and rescue commodity category invariant name}* - The invariant English name.

  - *{TXT:EDDI search and rescue commodity category name}* - The localized name.

  - *{BOOL:EDDI search and rescue commodity corrosive}* - True if the commodity is known to be corrosive

  - *{TXT:EDDI search and rescue commodity invariant name}* - The invariant English name.

  - *{TXT:EDDI search and rescue commodity name}* - The localized name.

  - *{BOOL:EDDI search and rescue commodity rare}* - True if the commodity is a rare market commodity

  - *{TXT:EDDI search and rescue localizedcommodityname}* - The localized name of the commodity recovered

  - *{DEC:EDDI search and rescue reward}* - The monetary reward for completing the search and rescue


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

