Triggered when your ship cancels a docking request at a station or outpost.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `station` The station at which the commander has cancelled docking

To respond to this event in VoiceAttack, create a command entitled ((EDDI docking cancelled)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI docking cancelled station}` The station at which the commander has cancelled docking

