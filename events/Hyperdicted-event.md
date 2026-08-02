Triggered when your ship is hyperdicted by a Thargoid.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.fuelremaining}*  - The amount of fuel remaining after this jump attempt

  - *{event.fuelused}*  - The amount of fuel used in this jump attempt

  - *{event.multicrew}*  - True if the ship is belongs to another player

  - *{event.taxi}*  - True if the ship is a transport (e.g. taxi or dropship)

  - *{event.ThargoidWar}*  - Thargoid war data, when applicable

  - *{event.ThargoidWar.CurrentState}*  - The current phase of the Thargoid war, as a localizable object.

  - *{event.ThargoidWar.CurrentState.invariantName}*  - The invariant English name.

  - *{event.ThargoidWar.CurrentState.name}*  - The localized name.

  - *{event.ThargoidWar.FailureState}*  - The next phase of the Thargoid war, if success is not achieved, as a localizable object.

  - *{event.ThargoidWar.FailureState.invariantName}*  - The invariant English name.

  - *{event.ThargoidWar.FailureState.name}*  - The localized name.

  - *{event.ThargoidWar.progress}*  - Percent progress in achieving a success state in the current phase of the Thargoid war. Progress can decrease if success is not reached before the weekly 'tick'.

  - *{event.ThargoidWar.remainingDays}*  - The number of remaining days in the current phase of the Thargoid war.

  - *{event.ThargoidWar.remainingPorts}*  - The number of ports which have not yet fallen into Thargoid control.

  - *{event.ThargoidWar.succeeded}*  - True if commanders have achieved a success state in the current phase of the Thargoid war.

  - *{event.ThargoidWar.SuccessState}*  - The next phase of the Thargoid war, if success is achieved, as a localizable object.

  - *{event.ThargoidWar.SuccessState.invariantName}*  - The invariant English name.

  - *{event.ThargoidWar.SuccessState.name}*  - The localized name.


To respond to this event in VoiceAttack, create a command entitled ((EDDI hyperdicted)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI hyperdicted fuelremaining}* - The amount of fuel remaining after this jump attempt

  - *{DEC:EDDI hyperdicted fuelused}* - The amount of fuel used in this jump attempt

  - *{BOOL:EDDI hyperdicted multicrew}* - True if the ship is belongs to another player

  - *{BOOL:EDDI hyperdicted taxi}* - True if the ship is a transport (e.g. taxi or dropship)

  - *{TXT:EDDI hyperdicted thargoid war current state invariant name}* - The invariant English name.

  - *{TXT:EDDI hyperdicted thargoid war current state name}* - The localized name.

  - *{TXT:EDDI hyperdicted thargoid war failure state invariant name}* - The invariant English name.

  - *{TXT:EDDI hyperdicted thargoid war failure state name}* - The localized name.

  - *{DEC:EDDI hyperdicted thargoid war progress}* - Percent progress in achieving a success state in the current phase of the Thargoid war. Progress can decrease if success is not reached before the weekly 'tick'.

  - *{INT:EDDI hyperdicted thargoid war remaining days}* - The number of remaining days in the current phase of the Thargoid war.

  - *{INT:EDDI hyperdicted thargoid war remaining ports}* - The number of ports which have not yet fallen into Thargoid control.

  - *{BOOL:EDDI hyperdicted thargoid war succeeded}* - True if commanders have achieved a success state in the current phase of the Thargoid war.

  - *{TXT:EDDI hyperdicted thargoid war success state invariant name}* - The invariant English name.

  - *{TXT:EDDI hyperdicted thargoid war success state name}* - The localized name.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

