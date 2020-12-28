Triggered when surface signal sources are detected.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `bodyname` The body where surface signals were detected

  * `surfacesignals` A list of SignalAmount objects (with properties 'source' and 'amount')

To respond to this event in VoiceAttack, create a command entitled ((EDDI surface signals detected)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI surface signals detected bodyname}` The body where surface signals were detected


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

