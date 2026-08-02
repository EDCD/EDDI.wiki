Triggered when upgrading a space suit to a new grade.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.grade}*  - The space suit's new grade

  - *{event.price}*  - The space suit's upgrade price

  - *{event.suit}*  - The space suit, as an object

  - *{event.suit.grade}*  - The space suit's grade

  - *{event.suit.invariantName}*  - The invariant English name.

  - *{event.suit.manufacturer}*  - The space suit's manufacturer, as an object

  - *{event.suit.manufacturer.name}*  - The manufacturer name

  - *{event.suit.manufacturer.phoneticname}*  - The phonetic name of the manufacturer, if it is known

  - *{event.suit.name}*  - The localized name.

  - *{event.suit.price}*  - The space suit's standard grade 1 price


To respond to this event in VoiceAttack, create a command entitled ((EDDI suit upgraded)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI suit upgraded grade}* - The space suit's new grade

  - *{INT:EDDI suit upgraded price}* - The space suit's upgrade price

  - *{INT:EDDI suit upgraded suit grade}* - The space suit's grade

  - *{TXT:EDDI suit upgraded suit invariant name}* - The invariant English name.

  - *{TXT:EDDI suit upgraded suit manufacturer name}* - The manufacturer name

  - *{TXT:EDDI suit upgraded suit manufacturer phoneticname}* - The phonetic name of the manufacturer, if it is known

  - *{TXT:EDDI suit upgraded suit name}* - The localized name.

  - *{DEC:EDDI suit upgraded suit price}* - The space suit's standard grade 1 price


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

