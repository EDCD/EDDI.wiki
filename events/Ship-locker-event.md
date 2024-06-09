Triggered when you obtain the contents of your ship's micro-resource materials locker.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.inventory}*  - The items stored in your ship's micro-resource materials locker (as a list of objects with `name`, `category`, and `amount` properties)

  - *{event.inventory[\<index\>].amount}*  - The amount of the micro resource

  - *{event.inventory[\<index\>].category}*  - The localized category of the micro resource

  - *{event.inventory[\<index\>].invariantCategory}*  - The invariant category of the micro resource

  - *{event.inventory[\<index\>].invariantName}*  - The invariant name of the micro resource

  - *{event.inventory[\<index\>].name}*  - The localized name of the micro resource


To respond to this event in VoiceAttack, create a command entitled ((EDDI ship locker)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI ship locker inventory}*  - The items stored in your ship's micro-resource materials locker (as a list of objects with `name`, `category`, and `amount` properties)

  - *{INT:EDDI ship locker inventory \<index\> amount}*  - The amount of the micro resource

  - *{TXT:EDDI ship locker inventory \<index\> category}*  - The localized category of the micro resource

  - *{TXT:EDDI ship locker inventory \<index\> invariant category}*  - The invariant category of the micro resource

  - *{TXT:EDDI ship locker inventory \<index\> invariant name}*  - The invariant name of the micro resource

  - *{TXT:EDDI ship locker inventory \<index\> name}*  - The localized name of the micro resource


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

