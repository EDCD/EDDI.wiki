Triggered periodically when pledged to a power.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `power` The name of the power to whom you are pledged

  * `rank` Your rank with the power

  * `merits` Your merits with the power

  * `timepledgeddays` The amount of time that you've been pledged, in days

  * `timepledgedweeks` The amount of time that you've been pledged, in weeks

To respond to this event in VoiceAttack, create a command entitled ((EDDI powerplay)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI powerplay merits}` Your merits with the power
  * `{TXT:EDDI powerplay power}` The name of the power to whom you are pledged
  * `{INT:EDDI powerplay rank}` Your rank with the power
  * `{INT:EDDI powerplay timepledgeddays}` The amount of time that you've been pledged, in days
  * `{DEC:EDDI powerplay timepledgedweeks}` The amount of time that you've been pledged, in weeks


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

