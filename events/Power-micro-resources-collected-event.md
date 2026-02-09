Triggered when collecting micro resources from a Powerplay contact.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.resourceamounts}*  - A list of collected micro resources with name, category, and amount for each

  - *{event.resourceamounts[\<index\>].amount}*  - The amount of the micro resource

  - *{event.resourceamounts[\<index\>].category}*  - The localized category of the micro resource

  - *{event.resourceamounts[\<index\>].invariantCategory}*  - The invariant category of the micro resource

  - *{event.resourceamounts[\<index\>].invariantName}*  - The invariant name of the micro resource

  - *{event.resourceamounts[\<index\>].name}*  - The localized name of the micro resource

  - *{event.totalamount}*  - The total count of micro resources collected


To respond to this event in VoiceAttack, create a command entitled ((EDDI power micro resources collected)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI power micro resources collected resourceamounts}*  - A list of collected micro resources with name, category, and amount for each

  - *{INT:EDDI power micro resources collected resourceamounts \<index\> amount}*  - The amount of the micro resource

  - *{TXT:EDDI power micro resources collected resourceamounts \<index\> category}*  - The localized category of the micro resource

  - *{TXT:EDDI power micro resources collected resourceamounts \<index\> invariant category}*  - The invariant category of the micro resource

  - *{TXT:EDDI power micro resources collected resourceamounts \<index\> invariant name}*  - The invariant name of the micro resource

  - *{TXT:EDDI power micro resources collected resourceamounts \<index\> name}*  - The localized name of the micro resource

  - *{INT:EDDI power micro resources collected totalamount}*  - The total count of micro resources collected


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

