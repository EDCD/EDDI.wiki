Triggered when your ship enters a station's no fire zone.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.weaponsdeployed}*  - True if the ship's weapons are deployed when entering the zone


To respond to this event in VoiceAttack, create a command entitled ((EDDI station no fire zone entered)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI station no fire zone entered weaponsdeployed}*  - True if the ship's weapons are deployed when entering the zone


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

