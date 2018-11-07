Triggered when a friendly commander changes status.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `status` Status: one of the following: Requested, Declined, Added, Lost, Offline, Online

  * `friend` the friend's commander name

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI friends status friend}` the friend's commander name
  * `{TXT:EDDI friends status status}` Status: one of the following: Requested, Declined, Added, Lost, Offline, Online

