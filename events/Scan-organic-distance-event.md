Triggered when entering and exiting organic sampling ranges.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.minimumdistance}*  - The minimum distance that you must travel from your prior sample location(s), in meters, before you can collect a fresh sample

  - *{event.organic}*  - An object holding data about the organism currently being sampled

  - *{event.organic.bonus}*  - The bonus credit value, as awarded when selling organic data

  - *{event.organic.genus}* 

  - *{event.organic.genus.invariantName}* 

  - *{event.organic.genus.localizedDescription}* 

  - *{event.organic.genus.name}* 

  - *{event.organic.invariantName}* 

  - *{event.organic.localizedName}* 

  - *{event.organic.minimumDistanceMeters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{event.organic.predictedMaximumValue}*  - The maximum value from all predictions of this genus.

  - *{event.organic.predictedMinimumValue}*  - The minimum value from all predictions of this genus.

  - *{event.organic.species}* 

  - *{event.organic.species.invariantName}* 

  - *{event.organic.species.localizedConditions}* 

  - *{event.organic.species.localizedDescription}* 

  - *{event.organic.species.name}* 

  - *{event.organic.variant}* 

  - *{event.organic.variant.invariantName}* 

  - *{event.organic.variant.name}* 

  - *{event.scanready}*  - True if you have traveled sufficiently far from your prior sample(s), false if you have re-entered a prior scan radius


To respond to this event in VoiceAttack, create a command entitled ((EDDI scan organic distance)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI scan organic distance minimumdistance}*  - The minimum distance that you must travel from your prior sample location(s), in meters, before you can collect a fresh sample

  - *{DEC:EDDI scan organic distance organic bonus}*  - The bonus credit value, as awarded when selling organic data

  - *{TXT:EDDI scan organic distance organic genus invariant name}* 

  - *{TXT:EDDI scan organic distance organic genus localized description}* 

  - *{TXT:EDDI scan organic distance organic genus name}* 

  - *{TXT:EDDI scan organic distance organic invariant name}* 

  - *{TXT:EDDI scan organic distance organic localized name}* 

  - *{INT:EDDI scan organic distance organic minimum distance meters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{DEC:EDDI scan organic distance organic predicted maximum value}*  - The maximum value from all predictions of this genus.

  - *{DEC:EDDI scan organic distance organic predicted minimum value}*  - The minimum value from all predictions of this genus.

  - *{TXT:EDDI scan organic distance organic species invariant name}* 

  - *{TXT:EDDI scan organic distance organic species localized conditions}* 

  - *{TXT:EDDI scan organic distance organic species localized description}* 

  - *{TXT:EDDI scan organic distance organic species name}* 

  - *{TXT:EDDI scan organic distance organic variant invariant name}* 

  - *{TXT:EDDI scan organic distance organic variant name}* 

  - *{BOOL:EDDI scan organic distance scanready}*  - True if you have traveled sufficiently far from your prior sample(s), false if you have re-entered a prior scan radius


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

