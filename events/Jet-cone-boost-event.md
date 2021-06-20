Triggered when enough material has been collected from a solar jet cone (at a white dwarf or neutron star) for a jump boost.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.boost}*  - the value of the boost


To respond to this event in VoiceAttack, create a command entitled ((EDDI jet cone boost)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI jet cone boost}*  - the value of the boost


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

