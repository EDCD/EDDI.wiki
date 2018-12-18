Triggered when performing a full system scan (honk).
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `bodies` The total number of bodies in the system

  * `nonbodies` The number of non-body signals

To respond to this event in VoiceAttack, create a command entitled ((EDDI discovery scan)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI discovery scan bodies}` The total number of bodies in the system
  * `{INT:EDDI discovery scan nonbodies}` The number of non-body signals

