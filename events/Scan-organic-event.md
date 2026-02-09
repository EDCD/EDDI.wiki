Triggered when an organic scan is made.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyId}*  - The numeric ID of the body where the organism was scanned

  - *{event.minSampleDistance}*  - The minimum distance in meters that you need to travel before you can scan this organism again (if known)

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

  - *{event.scanStage}*  - The numerical index of the scan type, if known (e.g. 1, 2, 3, or 4)

  - *{event.scanType}*  - The type of scan (e.g. 'Log' for the 1st scan, 'Sample' for the 2nd and 3rd scans, and then 'Analyse' once the genetic sampler completes processing the samples)

  - *{event.systemAddress}*  - The numeric ID of the star system where the organism was scanned


To respond to this event in VoiceAttack, create a command entitled ((EDDI scan organic)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI scan organic body id}*  - The numeric ID of the body where the organism was scanned

  - *{DEC:EDDI scan organic bonus}*  - The bonus credit value, as awarded when selling organic data

  - *{TXT:EDDI scan organic genus invariant name}* 

  - *{TXT:EDDI scan organic genus localized description}* 

  - *{TXT:EDDI scan organic genus name}* 

  - *{TXT:EDDI scan organic invariant name}* 

  - *{TXT:EDDI scan organic localized name}* 

  - *{INT:EDDI scan organic min sample distance}*  - The minimum distance in meters that you need to travel before you can scan this organism again (if known)

  - *{INT:EDDI scan organic minimum distance meters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{DEC:EDDI scan organic predicted maximum value}*  - The maximum value from all predictions of this genus.

  - *{DEC:EDDI scan organic predicted minimum value}*  - The minimum value from all predictions of this genus.

  - *{INT:EDDI scan organic scan stage}*  - The numerical index of the scan type, if known (e.g. 1, 2, 3, or 4)

  - *{TXT:EDDI scan organic scan type}*  - The type of scan (e.g. 'Log' for the 1st scan, 'Sample' for the 2nd and 3rd scans, and then 'Analyse' once the genetic sampler completes processing the samples)

  - *{TXT:EDDI scan organic species invariant name}* 

  - *{TXT:EDDI scan organic species localized conditions}* 

  - *{TXT:EDDI scan organic species localized description}* 

  - *{TXT:EDDI scan organic species name}* 

  - *{DEC:EDDI scan organic system address}*  - The numeric ID of the star system where the organism was scanned

  - *{TXT:EDDI scan organic variant invariant name}* 

  - *{TXT:EDDI scan organic variant name}* 


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

