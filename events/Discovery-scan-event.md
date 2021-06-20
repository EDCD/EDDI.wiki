Triggered when performing a full system scan (honk).

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.nonbodies}*  - the number of non-body signals

  - *{event.totalbodies}*  - the total number of discoverable bodies within the system


To respond to this event in VoiceAttack, create a command entitled ((EDDI discovery scan)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI discovery scan nonbodies}*  - the number of non-body signals

  - *{INT:EDDI discovery scan totalbodies}*  - the total number of discoverable bodies within the system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

