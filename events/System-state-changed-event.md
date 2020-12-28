Triggered when there is a change in the state of a watched system.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `match` The name of the pattern that this event matched

  * `system` The name of the system

  * `oldstate` The old state of the system

  * `newstate` The new state of the system

To respond to this event in VoiceAttack, create a command entitled ((EDDI system state changed)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI system state changed match}` The name of the pattern that this event matched
  * `{TXT:EDDI system state changed newstate}` The new state of the system
  * `{TXT:EDDI system state changed oldstate}` The old state of the system
  * `{TXT:EDDI system state changed system}` The name of the system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

