Triggered when your vessel (fighter, SRV, etc.) is destroyed.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.id}*  - The ID assigned to the vessel

  - *{event.isTelepresence}*  - Whether the vessel is controlled via telepresence

  - *{event.vesselDescription}*  - The localized vessel description (not available for fighters)

  - *{event.vesselDescriptionInvariant}*  - The invariant vessel description (not available for fighters)


To respond to this event in VoiceAttack, create a command entitled ((EDDI vessel destroyed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI vessel destroyed id}* - The ID assigned to the vessel

  - *{BOOL:EDDI vessel destroyed is telepresence}* - Whether the vessel is controlled via telepresence

  - *{TXT:EDDI vessel destroyed vessel description}* - The localized vessel description (not available for fighters)

  - *{TXT:EDDI vessel destroyed vessel description invariant}* - The invariant vessel description (not available for fighters)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

