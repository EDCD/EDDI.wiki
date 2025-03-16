Triggered when you scan a nav beacon, before the scan data for all the bodies in the system is written into the journal.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.numbodies}*  - The number of bodies included in the scan dump

  - *{event.systemAddress}*  - The numeric system address of the star system where the nav beacon is located


To respond to this event in VoiceAttack, create a command entitled ((EDDI nav beacon scan)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI nav beacon scan numbodies}*  - The number of bodies included in the scan dump

  - *{DEC:EDDI nav beacon scan system address}*  - The numeric system address of the star system where the nav beacon is located


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

