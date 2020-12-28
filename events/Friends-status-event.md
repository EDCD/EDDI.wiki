Triggered when a friendly commander changes status.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` the friend's commander name

  * `status` Status: one of the following: Requested, Declined, Added, Lost, Offline, Online

To respond to this event in VoiceAttack, create a command entitled ((EDDI friends status)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI friends status name}` the friend's commander name
  * `{TXT:EDDI friends status status}` Status: one of the following: Requested, Declined, Added, Lost, Offline, Online


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

