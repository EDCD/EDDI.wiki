Triggered after mapping a ring with the Surface Area Analysis scanner.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ringname` The name of the ring that was mapped

  * `reserves` The reserve level of the ring that was mapped, if the parent body has already been scanned

  * `composition` The composition of the ring that was mapped (Icy, Rocky, Metallic, etc.)

  * `mass` The mass of the ring that was mapped, in megatonnes

  * `innerradius` The inner radius of the ring that was mapped, in kilometers

  * `outerradius` The outer radius of the ring that was mapped, in kilometers

  * `probesused` The number of probes used to map the ring

To respond to this event in VoiceAttack, create a command entitled ((EDDI ring mapped)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI ring mapped composition}` The composition of the ring that was mapped (Icy, Rocky, Metallic, etc.)
  * `{DEC:EDDI ring mapped innerradius}` The inner radius of the ring that was mapped, in kilometers
  * `{DEC:EDDI ring mapped mass}` The mass of the ring that was mapped, in megatonnes
  * `{DEC:EDDI ring mapped outerradius}` The outer radius of the ring that was mapped, in kilometers
  * `{INT:EDDI ring mapped probesused}` The number of probes used to map the ring
  * `{TXT:EDDI ring mapped reserves}` The reserve level of the ring that was mapped, if the parent body has already been scanned
  * `{TXT:EDDI ring mapped ringname}` The name of the ring that was mapped


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

