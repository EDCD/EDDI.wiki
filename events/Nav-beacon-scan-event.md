Triggered when you scan a nav beacon, before the scan data for all the bodies in the system is written into the journal.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `numbodies` The number of bodies included in the scan dump

To respond to this event in VoiceAttack, create a command entitled ((EDDI nav beacon scan)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI nav beacon scan numbodies}` The number of bodies included in the scan dump


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

