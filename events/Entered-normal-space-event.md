Triggered when your ship enters normal space.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `system` The system at which the commander has entered normal space

  * `body` The nearest body to the commander when entering normal space

  * `bodytype` The type of the nearest body to the commander when entering normal space

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI entered normal space body}` The nearest body to the commander when entering normal space
  * `{TXT:EDDI entered normal space bodytype}` The type of the nearest body to the commander when entering normal space
  * `{TXT:EDDI entered normal space system}` The system at which the commander has entered normal space

