Triggered when your ship enters normal space.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `systemname` The system at which the commander has entered normal space

  * `bodyname` The nearest body to the commander when entering normal space

  * `bodytype` The localized type of the nearest body to the commander when entering normal space

  * `bodytype_invariant` The invariant type of the nearest body to the commander when entering normal space

  * `taxi` True if the ship is an Apex taxi

  * `multicrew` True if the ship is belongs to another player

To respond to this event in VoiceAttack, create a command entitled ((EDDI entered normal space)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI entered normal space bodyname}` The nearest body to the commander when entering normal space
  * `{TXT:EDDI entered normal space bodytype}` The localized type of the nearest body to the commander when entering normal space
  * `{TXT:EDDI entered normal space bodytype_invariant}` The invariant type of the nearest body to the commander when entering normal space
  * `{BOOL:EDDI entered normal space multicrew}` True if the ship is belongs to another player
  * `{TXT:EDDI entered normal space systemname}` The system at which the commander has entered normal space
  * `{BOOL:EDDI entered normal space taxi}` True if the ship is an Apex taxi


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

