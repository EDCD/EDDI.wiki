Triggered when there is a change in the controlling faction of a watched system.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `match` The name of the pattern that this event matched

  * `system` The name of the system

  * `oldfaction` The name of the old controlling faction of the system

  * `newfaction` The name of the new controlling faction of the system

To respond to this event in VoiceAttack, create a command entitled ((EDDI system faction changed)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI system faction changed match}` The name of the pattern that this event matched
  * `{TXT:EDDI system faction changed newfaction}` The name of the new controlling faction of the system
  * `{TXT:EDDI system faction changed oldfaction}` The name of the old controlling faction of the system
  * `{TXT:EDDI system faction changed system}` The name of the system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

