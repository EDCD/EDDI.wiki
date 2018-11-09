Triggered when you reach a new rank with an engineer.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `engineer` The name of the engineer with whom you have progressed

  * `rank` The rank of your relationship with the engineer

To respond to this event in VoiceAttack, create a command entitled ((EDDI engineer progressed)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI engineer progressed engineer}` The name of the engineer with whom you have progressed
  * `{INT:EDDI engineer progressed rank}` The rank of your relationship with the engineer

