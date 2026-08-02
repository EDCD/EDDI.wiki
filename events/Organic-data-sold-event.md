Triggered when you sell exobiology data.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bonus}*  - The bonus for first discoveries

  - *{event.organics}*  - Full object data for the sold biological variants

  - *{event.organics[\<index\>].bonus}*  - The bonus credit value, as awarded when selling organic data. The bonus value is assumed to apply when a first footfall has been registered.

  - *{event.organics[\<index\>].genus}*  - Genus details

  - *{event.organics[\<index\>].genus.invariantName}*  - The invariant English name.

  - *{event.organics[\<index\>].genus.localizedDescription}*  - the organic genus's localized description

  - *{event.organics[\<index\>].genus.name}*  - The localized name.

  - *{event.organics[\<index\>].invariantName}*  - The invariant name of the organic

  - *{event.organics[\<index\>].localizedName}*  - The localized name of the organic

  - *{event.organics[\<index\>].minimumDistanceMeters}*  - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{event.organics[\<index\>].species}*  - Species details

  - *{event.organics[\<index\>].species.genus}*  - The genus for this species

  - *{event.organics[\<index\>].species.genus.invariantName}*  - The invariant English name.

  - *{event.organics[\<index\>].species.genus.localizedDescription}*  - the organic genus's localized description

  - *{event.organics[\<index\>].species.genus.name}*  - The localized name.

  - *{event.organics[\<index\>].species.invariantName}*  - The invariant English name.

  - *{event.organics[\<index\>].species.localizedConditions}*  - the organic species's localized conditions

  - *{event.organics[\<index\>].species.localizedDescription}*  - the organic species's localized description

  - *{event.organics[\<index\>].species.name}*  - The localized name.

  - *{event.organics[\<index\>].species.value}*  - The credit value for this species

  - *{event.organics[\<index\>].value}*  - The base credit value, as awarded when selling organic data

  - *{event.organics[\<index\>].variant}*  - Variant details

  - *{event.organics[\<index\>].variant.invariantName}*  - The invariant English name.

  - *{event.organics[\<index\>].variant.name}*  - The localized name.

  - *{event.species}*  - A list of the species names included in the data sold

  - *{event.species[\<index\>]}* 

  - *{event.total}*  - The total credits received

  - *{event.value}*  - The base value for selling the exobiology data


To respond to this event in VoiceAttack, create a command entitled ((EDDI organic data sold)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI organic data sold bonus}* - The bonus for first discoveries

  - *{INT:EDDI organic data sold organics}* - Full object data for the sold biological variants

  - *{DEC:EDDI organic data sold organics \<index\> bonus}* - The bonus credit value, as awarded when selling organic data. The bonus value is assumed to apply when a first footfall has been registered.

  - *{TXT:EDDI organic data sold organics \<index\> genus invariant name}* - The invariant English name.

  - *{TXT:EDDI organic data sold organics \<index\> genus localized description}* - the organic genus's localized description

  - *{TXT:EDDI organic data sold organics \<index\> genus name}* - The localized name.

  - *{TXT:EDDI organic data sold organics \<index\> invariant name}* - The invariant name of the organic

  - *{TXT:EDDI organic data sold organics \<index\> localized name}* - The localized name of the organic

  - *{INT:EDDI organic data sold organics \<index\> minimum distance meters}* - The minimum distance that you must travel before you can collect a fresh sample of this genus (if known)

  - *{TXT:EDDI organic data sold organics \<index\> species genus invariant name}* - The invariant English name.

  - *{TXT:EDDI organic data sold organics \<index\> species genus localized description}* - the organic genus's localized description

  - *{TXT:EDDI organic data sold organics \<index\> species genus name}* - The localized name.

  - *{TXT:EDDI organic data sold organics \<index\> species invariant name}* - The invariant English name.

  - *{TXT:EDDI organic data sold organics \<index\> species localized conditions}* - the organic species's localized conditions

  - *{TXT:EDDI organic data sold organics \<index\> species localized description}* - the organic species's localized description

  - *{TXT:EDDI organic data sold organics \<index\> species name}* - The localized name.

  - *{DEC:EDDI organic data sold organics \<index\> species value}* - The credit value for this species

  - *{DEC:EDDI organic data sold organics \<index\> value}* - The base credit value, as awarded when selling organic data

  - *{TXT:EDDI organic data sold organics \<index\> variant invariant name}* - The invariant English name.

  - *{TXT:EDDI organic data sold organics \<index\> variant name}* - The localized name.

  - *{INT:EDDI organic data sold species}* - A list of the species names included in the data sold

  - *{TXT:EDDI organic data sold species \<index\>}*

  - *{DEC:EDDI organic data sold total}* - The total credits received

  - *{DEC:EDDI organic data sold value}* - The base value for selling the exobiology data


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

