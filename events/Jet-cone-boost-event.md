Triggered when enough material has been collected from a solar jet cone (at a white dwarf or neutron star) for a jump boost.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `boost` the value of the boost

To respond to this event in VoiceAttack, create a command entitled ((EDDI jet cone boost)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI jet cone boost boost}` the value of the boost


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

