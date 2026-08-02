Triggered when upgrading a hand weapon to a new grade.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.cost}*  - The weapon's upgrade cost

  - *{event.grade}*  - The weapon's new grade

  - *{event.weapon}*  - The weapon, as an object

  - *{event.weapon.invariantName}*  - The invariant English name.

  - *{event.weapon.manufacturer}*  - The weapon's manufacturer, as an object

  - *{event.weapon.manufacturer.name}*  - The manufacturer name

  - *{event.weapon.manufacturer.phoneticname}*  - The phonetic name of the manufacturer, if it is known

  - *{event.weapon.name}*  - The localized name.

  - *{event.weapon.price}*  - The weapon's standard grade 1 price

  - *{event.weapon.type}*  - The weapon's type, as an object

  - *{event.weapon.type.invariantName}*  - The invariant English name.

  - *{event.weapon.type.name}*  - The localized name.


To respond to this event in VoiceAttack, create a command entitled ((EDDI hand weapon upgraded)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI hand weapon upgraded cost}* - The weapon's upgrade cost

  - *{INT:EDDI hand weapon upgraded grade}* - The weapon's new grade

  - *{TXT:EDDI hand weapon upgraded weapon invariant name}* - The invariant English name.

  - *{TXT:EDDI hand weapon upgraded weapon manufacturer name}* - The manufacturer name

  - *{TXT:EDDI hand weapon upgraded weapon manufacturer phoneticname}* - The phonetic name of the manufacturer, if it is known

  - *{TXT:EDDI hand weapon upgraded weapon name}* - The localized name.

  - *{INT:EDDI hand weapon upgraded weapon price}* - The weapon's standard grade 1 price

  - *{TXT:EDDI hand weapon upgraded weapon type invariant name}* - The invariant English name.

  - *{TXT:EDDI hand weapon upgraded weapon type name}* - The localized name.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

