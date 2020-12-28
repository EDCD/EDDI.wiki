Triggered after mapping a ring with the Surface Area Analysis scanner.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ringname` The name of the ring that was mapped

  * `reserves` The reserve level of the ring that was mapped, if the parent body has already been scanned

  * `composition` The reserve level of the ring that was mapped, if the parent body has already been scanned

  * `mass` The reserve level of the ring that was mapped, if the parent body has already been scanned

  * `innerradius` The reserve level of the ring that was mapped, if the parent body has already been scanned

  * `outerradius` The reserve level of the ring that was mapped, if the parent body has already been scanned

  * `probesused` The parent body object, if the parent body has already been scanned

To respond to this event in VoiceAttack, create a command entitled ((EDDI ring mapped)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI ring mapped composition}` The reserve level of the ring that was mapped, if the parent body has already been scanned
  * `{DEC:EDDI ring mapped innerradius}` The reserve level of the ring that was mapped, if the parent body has already been scanned
  * `{DEC:EDDI ring mapped mass}` The reserve level of the ring that was mapped, if the parent body has already been scanned
  * `{DEC:EDDI ring mapped outerradius}` The reserve level of the ring that was mapped, if the parent body has already been scanned
  * `{INT:EDDI ring mapped probesused}` The parent body object, if the parent body has already been scanned
  * `{TXT:EDDI ring mapped reserves}` The reserve level of the ring that was mapped, if the parent body has already been scanned
  * `{TXT:EDDI ring mapped ringname}` The name of the ring that was mapped


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

