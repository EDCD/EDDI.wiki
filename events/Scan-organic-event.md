Triggered when an organic scan is made.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyId}*  - The numeric ID of the body where the organism was scanned

  - *{event.minSampleDistance}*  - The minimum distance in meters that you need to travel before you can scan this organism again (if known)

  - *{event.organic}*  - An object holding data about the organism currently being sampled

  - *{event.organic.bonus}*  - The bonus credit value, as awarded when selling organic data. The bonus value is assumed to apply when a first footfall has been registered.

  - *{event.organic.genus}*  - Genus details

  - *{event.organic.genus.invariantName}* 

  - *{event.organic.genus.localizedDescription}* 

  - *{event.organic.genus.name}* 

  - *{event.organic.invariantName}*  - The invariant name of the organic

  - *{event.organic.localizedName}*  - The localized name of the organic

  - *{event.organic.minimumDistanceMeters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{event.organic.species}*  - Species details

  - *{event.organic.species.genus}*  - The genus for this species

  - *{event.organic.species.genus.invariantName}* 

  - *{event.organic.species.genus.localizedDescription}* 

  - *{event.organic.species.genus.name}* 

  - *{event.organic.species.invariantName}* 

  - *{event.organic.species.localizedConditions}* 

  - *{event.organic.species.localizedDescription}* 

  - *{event.organic.species.name}* 

  - *{event.organic.species.value}*  - The credit value for this species

  - *{event.organic.value}*  - The base credit value, as awarded when selling organic data

  - *{event.organic.variant}*  - Variant details

  - *{event.organic.variant.invariantName}* 

  - *{event.organic.variant.name}* 

  - *{event.scanStage}*  - The numerical index of the scan type, if known (e.g. 1, 2, 3, or 4)

  - *{event.scanType}*  - The type of scan (e.g. 'Log' for the 1st scan, 'Sample' for the 2nd and 3rd scans, and then 'Analyse' once the genetic sampler completes processing the samples)

  - *{event.systemAddress}*  - The numeric ID of the star system where the organism was scanned


To respond to this event in VoiceAttack, create a command entitled ((EDDI scan organic)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI scan organic body id}*  - The numeric ID of the body where the organism was scanned

  - *{DEC:EDDI scan organic bonus}*  - The bonus credit value, as awarded when selling organic data. The bonus value is assumed to apply when a first footfall has been registered.

  - *{TXT:EDDI scan organic genus invariant name}* 

  - *{TXT:EDDI scan organic genus localized description}* 

  - *{TXT:EDDI scan organic genus name}* 

  - *{TXT:EDDI scan organic invariant name}*  - The invariant name of the organic

  - *{TXT:EDDI scan organic localized name}*  - The localized name of the organic

  - *{INT:EDDI scan organic min sample distance}*  - The minimum distance in meters that you need to travel before you can scan this organism again (if known)

  - *{INT:EDDI scan organic minimum distance meters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{INT:EDDI scan organic scan stage}*  - The numerical index of the scan type, if known (e.g. 1, 2, 3, or 4)

  - *{TXT:EDDI scan organic scan type}*  - The type of scan (e.g. 'Log' for the 1st scan, 'Sample' for the 2nd and 3rd scans, and then 'Analyse' once the genetic sampler completes processing the samples)

  - *{TXT:EDDI scan organic species genus invariant name}* 

  - *{TXT:EDDI scan organic species genus localized description}* 

  - *{TXT:EDDI scan organic species genus name}* 

  - *{TXT:EDDI scan organic species invariant name}* 

  - *{TXT:EDDI scan organic species localized conditions}* 

  - *{TXT:EDDI scan organic species localized description}* 

  - *{TXT:EDDI scan organic species name}* 

  - *{DEC:EDDI scan organic species value}*  - The credit value for this species

  - *{DEC:EDDI scan organic system address}*  - The numeric ID of the star system where the organism was scanned

  - *{DEC:EDDI scan organic value}*  - The base credit value, as awarded when selling organic data

  - *{TXT:EDDI scan organic variant invariant name}* 

  - *{TXT:EDDI scan organic variant name}* 


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

