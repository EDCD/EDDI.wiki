Lists the contents of your backpack when you disembark.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.inventory}*  - The backpack items that you are carrying (as a list of objects with `name`, `category`, and `amount` properties)

  - *{event.inventory[\<index\>].amount}* 

  - *{event.inventory[\<index\>].category}* 

  - *{event.inventory[\<index\>].name}* 

  - *{event.inventory[\<index\>].price}* 


To respond to this event in VoiceAttack, create a command entitled ((EDDI backpack)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI backpack inventory}*  - The backpack items that you are carrying (as a list of objects with `name`, `category`, and `amount` properties)

  - *{INT:EDDI backpack inventory \<index\> amount}* 

  - *{TXT:EDDI backpack inventory \<index\> category}* 

  - *{TXT:EDDI backpack inventory \<index\> name}* 

  - *{INT:EDDI backpack inventory \<index\> price}* 


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

