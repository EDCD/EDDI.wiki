Triggered when your ship undocks from a station or outpost.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `station` The station from which the commander has undocked

To respond to this event in VoiceAttack, create a command entitled ((EDDI undocked)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI undocked station}` The station from which the commander has undocked

