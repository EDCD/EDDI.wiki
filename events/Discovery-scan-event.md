Triggered when performing a full system scan (honk).
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `totalbodies` the total number of discoverable bodies within the system

  * `nonbodies` The number of non-body signals

To respond to this event in VoiceAttack, create a command entitled ((EDDI discovery scan)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI discovery scan nonbodies}` The number of non-body signals
  * `{INT:EDDI discovery scan totalbodies}` the total number of discoverable bodies within the system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

