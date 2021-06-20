Triggered when your ratings are reported.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.combat}*  - The commander's combat rating (this is an object)

  - *{event.combat.invariantName}* 

  - *{event.combat.name}* 

  - *{event.combat.rank}* 

  - *{event.cqc}*  - The commander's CQC rating (this is an object)

  - *{event.cqc.invariantName}* 

  - *{event.cqc.name}* 

  - *{event.cqc.rank}* 

  - *{event.empire}*  - The commander's empire rating (this is an object)

  - *{event.empire.feminineInvariantName}* 

  - *{event.empire.femininename}* 

  - *{event.empire.invariantName}* 

  - *{event.empire.name}* 

  - *{event.exobiologist}*  - The commander's exobiologist rating  (this is an object)

  - *{event.exobiologist.invariantName}* 

  - *{event.exobiologist.name}* 

  - *{event.exobiologist.rank}* 

  - *{event.exploration}*  - The commander's exploration rating (this is an object)

  - *{event.exploration.invariantName}* 

  - *{event.exploration.name}* 

  - *{event.exploration.rank}* 

  - *{event.federation}*  - The commander's federation rating (this is an object)

  - *{event.federation.invariantName}* 

  - *{event.federation.name}* 

  - *{event.federation.rank}* 

  - *{event.mercenary}*  - The commander's mercenary rating  (this is an object)

  - *{event.mercenary.invariantName}* 

  - *{event.mercenary.name}* 

  - *{event.mercenary.rank}* 

  - *{event.trade}*  - The commander's trading rating (this is an object)

  - *{event.trade.invariantName}* 

  - *{event.trade.name}* 

  - *{event.trade.rank}* 


To respond to this event in VoiceAttack, create a command entitled ((EDDI commander ratings)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI commander ratings combat invariant name}* 

  - *{TXT:EDDI commander ratings combat name}* 

  - *{INT:EDDI commander ratings combat rank}* 

  - *{TXT:EDDI commander ratings cqc invariant name}* 

  - *{TXT:EDDI commander ratings cqc name}* 

  - *{INT:EDDI commander ratings cqc rank}* 

  - *{TXT:EDDI commander ratings empire feminine invariant name}* 

  - *{TXT:EDDI commander ratings empire femininename}* 

  - *{TXT:EDDI commander ratings empire invariant name}* 

  - *{TXT:EDDI commander ratings empire name}* 

  - *{TXT:EDDI commander ratings exobiologist invariant name}* 

  - *{TXT:EDDI commander ratings exobiologist name}* 

  - *{INT:EDDI commander ratings exobiologist rank}* 

  - *{TXT:EDDI commander ratings exploration invariant name}* 

  - *{TXT:EDDI commander ratings exploration name}* 

  - *{INT:EDDI commander ratings exploration rank}* 

  - *{TXT:EDDI commander ratings federation invariant name}* 

  - *{TXT:EDDI commander ratings federation name}* 

  - *{INT:EDDI commander ratings federation rank}* 

  - *{TXT:EDDI commander ratings mercenary invariant name}* 

  - *{TXT:EDDI commander ratings mercenary name}* 

  - *{INT:EDDI commander ratings mercenary rank}* 

  - *{TXT:EDDI commander ratings trade invariant name}* 

  - *{TXT:EDDI commander ratings trade name}* 

  - *{INT:EDDI commander ratings trade rank}* 


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

