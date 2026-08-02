Triggered when you have died.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.killers}*  - A list of objects describing your killers

  - *{event.killers[\<index\>].equipment}*  - the killer's equipment

  - *{event.killers[\<index\>].name}*  - the killer's name

  - *{event.killers[\<index\>].rating}*  - the killer's localized combat rating


To respond to this event in VoiceAttack, create a command entitled ((EDDI died)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI died killers}* - A list of objects describing your killers

  - *{TXT:EDDI died killers \<index\> equipment}* - the killer's equipment

  - *{TXT:EDDI died killers \<index\> name}* - the killer's name

  - *{TXT:EDDI died killers \<index\> rating}* - the killer's localized combat rating


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

