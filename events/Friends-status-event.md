Triggered when a friendly commander changes status.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - the friend's commander name

  - *{event.status}*  - one of the following: Requested, Declined, Added, Lost, Offline, Online


To respond to this event in VoiceAttack, create a command entitled ((EDDI friends status)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI friends status}*  - one of the following: Requested, Declined, Added, Lost, Offline, Online

  - *{TXT:EDDI friends status name}*  - the friend's commander name


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

