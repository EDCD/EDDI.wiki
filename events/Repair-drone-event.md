Triggered when your ship is repaired via a repair limpet controller.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `hull` The amount of damage repaired in the ship's hull

  * `cockpit` The amount of damage repaired in the ship's cockpit

  * `corrosion` The amount of corrosion damage repaired

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI repair drone cockpit}` The amount of damage repaired in the ship's cockpit
  * `{DEC:EDDI repair drone corrosion}` The amount of corrosion damage repaired
  * `{DEC:EDDI repair drone hull}` The amount of damage repaired in the ship's hull

