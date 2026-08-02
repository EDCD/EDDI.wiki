Triggered when you dock a vessel (fighter, SRV, etc) with your ship.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.deployedVessels}*  - A list of currently deployed vessels, as objects

  - *{event.deployedVessels[\<index\>].invariantName}*  - The invariant English name.

  - *{event.deployedVessels[\<index\>].name}*  - The localized name.

  - *{event.id}*  - The ID assigned to the vessel

  - *{event.isTelepresence}*  - Whether the vessel is controlled via telepresence

  - *{event.vesselDescription}*  - The localized vessel description (not available for fighters)

  - *{event.vesselDescriptionInvariant}*  - The invariant vessel description (not available for fighters)


To respond to this event in VoiceAttack, create a command entitled ((EDDI vessel docked)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI vessel docked deployed vessels}* - A list of currently deployed vessels, as objects

  - *{TXT:EDDI vessel docked deployed vessels \<index\> invariant name}* - The invariant English name.

  - *{TXT:EDDI vessel docked deployed vessels \<index\> name}* - The localized name.

  - *{INT:EDDI vessel docked id}* - The ID assigned to the vessel

  - *{BOOL:EDDI vessel docked is telepresence}* - Whether the vessel is controlled via telepresence

  - *{TXT:EDDI vessel docked vessel description}* - The localized vessel description (not available for fighters)

  - *{TXT:EDDI vessel docked vessel description invariant}* - The invariant vessel description (not available for fighters)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

