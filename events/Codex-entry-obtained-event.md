Triggered when a codex entry is obtained.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.categoryName}*  - An invariant category for the entry.

  - *{event.entryName}*  - An invariant name of the entry.

  - *{event.geology}*  - Details of codex entries for geology and anomalies.

  - *{event.geology.invariantName}*  - The invariant English name.

  - *{event.geology.localizedDescription}*  - localized description

  - *{event.geology.name}*  - The localized name.

  - *{event.geology.type}*  - type, as an object

  - *{event.geology.type.description}*  - localized description

  - *{event.geology.type.invariantName}*  - The invariant English name.

  - *{event.geology.type.name}*  - The localized name.

  - *{event.guardian}*  - Details of codex entries for the Guardian civilization.

  - *{event.guardian.invariantName}*  - The invariant English name.

  - *{event.guardian.localizedDescription}*  - localized description

  - *{event.guardian.name}*  - The localized name.

  - *{event.newEntry}*  - True if this is a new personal discovery galaxy-wide.

  - *{event.newRegionEntry}*  - True if this is a new personal discovery within the current stellar region.

  - *{event.newTrait}*  - True if one or more new traits were discovered.

  - *{event.organic}*  - Details of codex entries for organics.

  - *{event.organic.bonus}*  - The bonus credit value, as awarded when selling organic data. The bonus value is assumed to apply when a first footfall has been registered.

  - *{event.organic.genus}*  - Genus details

  - *{event.organic.genus.invariantName}*  - The invariant English name.

  - *{event.organic.genus.localizedDescription}*  - the organic genus's localized description

  - *{event.organic.genus.name}*  - The localized name.

  - *{event.organic.invariantName}*  - The invariant name of the organic

  - *{event.organic.localizedName}*  - The localized name of the organic

  - *{event.organic.minimumDistanceMeters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{event.organic.species}*  - Species details

  - *{event.organic.species.genus}*  - The genus for this species

  - *{event.organic.species.genus.invariantName}*  - The invariant English name.

  - *{event.organic.species.genus.localizedDescription}*  - the organic genus's localized description

  - *{event.organic.species.genus.name}*  - The localized name.

  - *{event.organic.species.invariantName}*  - The invariant English name.

  - *{event.organic.species.localizedConditions}*  - the organic species's localized conditions

  - *{event.organic.species.localizedDescription}*  - the organic species's localized description

  - *{event.organic.species.name}*  - The localized name.

  - *{event.organic.species.value}*  - The credit value for this species

  - *{event.organic.value}*  - The base credit value, as awarded when selling organic data

  - *{event.organic.variant}*  - Variant details

  - *{event.organic.variant.invariantName}*  - The invariant English name.

  - *{event.organic.variant.name}*  - The localized name.

  - *{event.region}*  - The stellar region where the discovery was found.

  - *{event.stellarBody}*  - Details of codex entries for stellar bodies.

  - *{event.stellarBody.invariantName}*  - The invariant English name.

  - *{event.stellarBody.localizedDescription}*  - localized description

  - *{event.stellarBody.name}*  - The localized name.

  - *{event.stellarBody.type}*  - type, as an object

  - *{event.stellarBody.type.invariantName}*  - The invariant English name.

  - *{event.stellarBody.type.name}*  - The localized name.

  - *{event.subCategoryName}*  - An invariant subcategory for the entry.

  - *{event.systemAddress}*  - The system numerical address of the star system where the entry was discovered.

  - *{event.systemName}*  - The system name of the star system where the entry was discovered.

  - *{event.thargoid}*  - Details of codex entries for the Thargoid civilization.

  - *{event.thargoid.invariantName}*  - The invariant English name.

  - *{event.thargoid.localizedDescription}*  - localized description

  - *{event.thargoid.name}*  - The localized name.

  - *{event.voucherAmount}*  - The credit voucher amount awarded for the discovery, if any


To respond to this event in VoiceAttack, create a command entitled ((EDDI codex entry obtained)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI codex entry obtained category name}* - An invariant category for the entry.

  - *{TXT:EDDI codex entry obtained entry name}* - An invariant name of the entry.

  - *{TXT:EDDI codex entry obtained geology invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained geology localized description}* - localized description

  - *{TXT:EDDI codex entry obtained geology name}* - The localized name.

  - *{TXT:EDDI codex entry obtained geology type description}* - localized description

  - *{TXT:EDDI codex entry obtained geology type invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained geology type name}* - The localized name.

  - *{TXT:EDDI codex entry obtained guardian invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained guardian localized description}* - localized description

  - *{TXT:EDDI codex entry obtained guardian name}* - The localized name.

  - *{BOOL:EDDI codex entry obtained new entry}* - True if this is a new personal discovery galaxy-wide.

  - *{BOOL:EDDI codex entry obtained new region entry}* - True if this is a new personal discovery within the current stellar region.

  - *{BOOL:EDDI codex entry obtained new trait}* - True if one or more new traits were discovered.

  - *{DEC:EDDI codex entry obtained organic bonus}* - The bonus credit value, as awarded when selling organic data. The bonus value is assumed to apply when a first footfall has been registered.

  - *{TXT:EDDI codex entry obtained organic genus invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained organic genus localized description}* - the organic genus's localized description

  - *{TXT:EDDI codex entry obtained organic genus name}* - The localized name.

  - *{TXT:EDDI codex entry obtained organic invariant name}* - The invariant name of the organic

  - *{TXT:EDDI codex entry obtained organic localized name}* - The localized name of the organic

  - *{INT:EDDI codex entry obtained organic minimum distance meters}* - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{TXT:EDDI codex entry obtained organic species genus invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained organic species genus localized description}* - the organic genus's localized description

  - *{TXT:EDDI codex entry obtained organic species genus name}* - The localized name.

  - *{TXT:EDDI codex entry obtained organic species invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained organic species localized conditions}* - the organic species's localized conditions

  - *{TXT:EDDI codex entry obtained organic species localized description}* - the organic species's localized description

  - *{TXT:EDDI codex entry obtained organic species name}* - The localized name.

  - *{DEC:EDDI codex entry obtained organic species value}* - The credit value for this species

  - *{DEC:EDDI codex entry obtained organic value}* - The base credit value, as awarded when selling organic data

  - *{TXT:EDDI codex entry obtained organic variant invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained organic variant name}* - The localized name.

  - *{TXT:EDDI codex entry obtained region}* - The stellar region where the discovery was found.

  - *{TXT:EDDI codex entry obtained stellar body invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained stellar body localized description}* - localized description

  - *{TXT:EDDI codex entry obtained stellar body name}* - The localized name.

  - *{TXT:EDDI codex entry obtained stellar body type invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained stellar body type name}* - The localized name.

  - *{TXT:EDDI codex entry obtained sub category name}* - An invariant subcategory for the entry.

  - *{DEC:EDDI codex entry obtained system address}* - The system numerical address of the star system where the entry was discovered.

  - *{TXT:EDDI codex entry obtained system name}* - The system name of the star system where the entry was discovered.

  - *{TXT:EDDI codex entry obtained thargoid invariant name}* - The invariant English name.

  - *{TXT:EDDI codex entry obtained thargoid localized description}* - localized description

  - *{TXT:EDDI codex entry obtained thargoid name}* - The localized name.

  - *{INT:EDDI codex entry obtained voucher amount}* - The credit voucher amount awarded for the discovery, if any


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

