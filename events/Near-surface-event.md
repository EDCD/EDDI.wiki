Triggered when you enter or depart the gravity well around a surface.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `approaching_surface` A boolean value. True if you are entering the gravity well and and false if you are leaving

  * `system` The name of the starsystem

  * `body` The name of the body

To respond to this event in VoiceAttack, create a command entitled ((EDDI near surface)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI near surface approaching_surface}` A boolean value. True if you are entering the gravity well and and false if you are leaving
  * `{TXT:EDDI near surface body}` The name of the body
  * `{TXT:EDDI near surface system}` The name of the starsystem

