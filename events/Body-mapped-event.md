Triggered after mapping a body with the Surface Area Analysis scanner.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the body that has been mapped

  * `probesused` The number of probes used to map the body

  * `efficiencytarget` The efficiency target for the number of probes used to map the body

To respond to this event in VoiceAttack, create a command entitled ((EDDI body mapped)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI body mapped efficiencytarget}` The efficiency target for the number of probes used to map the body
  * `{TXT:EDDI body mapped name}` The name of the body that has been mapped
  * `{INT:EDDI body mapped probesused}` The number of probes used to map the body

