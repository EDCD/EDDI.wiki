Triggered when there is any change to the contents of the suit backpack.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.added}*  - The items added to your backpack (as a list of objects)

  - *{event.added[\<index\>].amount}* 

  - *{event.added[\<index\>].category}* 

  - *{event.added[\<index\>].name}* 

  - *{event.added[\<index\>].price}* 

  - *{event.removed}*  - The items added to your backpack (as a list of objects)

  - *{event.removed[\<index\>].amount}* 

  - *{event.removed[\<index\>].category}* 

  - *{event.removed[\<index\>].name}* 

  - *{event.removed[\<index\>].price}* 


To respond to this event in VoiceAttack, create a command entitled ((EDDI backpack changed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI backpack changed added}*  - The items added to your backpack (as a list of objects)

  - *{INT:EDDI backpack changed added \<index\> amount}* 

  - *{TXT:EDDI backpack changed added \<index\> category}* 

  - *{TXT:EDDI backpack changed added \<index\> name}* 

  - *{INT:EDDI backpack changed added \<index\> price}* 

  - *{INT:EDDI backpack changed removed}*  - The items added to your backpack (as a list of objects)

  - *{INT:EDDI backpack changed removed \<index\> amount}* 

  - *{TXT:EDDI backpack changed removed \<index\> category}* 

  - *{TXT:EDDI backpack changed removed \<index\> name}* 

  - *{INT:EDDI backpack changed removed \<index\> price}* 


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

