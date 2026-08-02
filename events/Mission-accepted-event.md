Triggered when you accept a mission.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The amount of the commodity or micro-resource, passengers, or targets involved in the mission (if applicable)

  - *{event.commodity}*  - The commodity involved in the mission (if applicable)

  - *{event.communal}*  - True if the mission is a community goal

  - *{event.destinationstation}*  - The destination station for the mission (if applicable)

  - *{event.destinationsystem}*  - The destination system for the mission (if applicable)

  - *{event.expiry}*  - The expiry date of the mission

  - *{event.faction}*  - The faction issuing the mission

  - *{event.influence}*  - The increase in the faction's influence in the system gained when completing this mission, if any

  - *{event.invariantTags}*  - An unlocalized list of mission tags / attributes

  - *{event.invariantTags[\<index\>]}* 

  - *{event.localisedname}*  - The localised name of the mission

  - *{event.microresource}*  - The micro-resource (on foot item) involved in the mission (if applicable)

  - *{event.Mission}*  - The mission object

  - *{event.Mission.amount}*  - The amount of the commodity or micro-resource required to complete the mission.

  - *{event.Mission.cargodepot}*  - true if the mission delivers to a cargo depot

  - *{event.Mission.collected}*  - The quantity of mission cargo which has been collected at a cargo depot

  - *{event.Mission.commodity}*  - The localized name of the commodity required to complete the mission, as applicable

  - *{event.Mission.CommodityDefinition}*  - The commodity object for the commodity required to complete the mission, as applicable

  - *{event.Mission.CommodityDefinition.avgprice}*  - The latest known average market price for the commodity

  - *{event.Mission.CommodityDefinition.category}*  - the category of the commodity (e.g. Foods, Machinery, Technology)

  - *{event.Mission.CommodityDefinition.Category}*  - the category of the commodity, as an object

  - *{event.Mission.CommodityDefinition.Category.invariantName}*  - The invariant English name.

  - *{event.Mission.CommodityDefinition.Category.name}*  - The localized name.

  - *{event.Mission.CommodityDefinition.corrosive}*  - True if the commodity is known to be corrosive

  - *{event.Mission.CommodityDefinition.invariantName}*  - The invariant English name.

  - *{event.Mission.CommodityDefinition.name}*  - The localized name.

  - *{event.Mission.CommodityDefinition.rare}*  - True if the commodity is a rare market commodity

  - *{event.Mission.communal}*  - true if the mission is a communnity goal

  - *{event.Mission.communalContribution}*  - (for community goals) the amount contributed

  - *{event.Mission.communalPercentileBand}*  - (for community goals) the percentile band for your current contributions

  - *{event.Mission.communalTier}*  - (for community goals) the current award tier

  - *{event.Mission.delivered}*  - The quantity of mission cargo which has been delivered to a cargo depot

  - *{event.Mission.destinationstation}*  - destination station of the mission (if applicable)

  - *{event.Mission.destinationsystem}*  - destination system of the mission (if applicable)

  - *{event.Mission.destinationsystems}*  - list of destination systems for missions with multiple destinations

  - *{event.Mission.destinationsystems[\<index\>].systemAddress}*  - the unique numeric address of the star system

  - *{event.Mission.destinationsystems[\<index\>].systemName}*  - the name of the star system

  - *{event.Mission.destinationsystems[\<index\>].x}*  - the x-coordinate of the star system

  - *{event.Mission.destinationsystems[\<index\>].y}*  - the y-coordinate of the star system

  - *{event.Mission.destinationsystems[\<index\>].z}*  - the z-coordinate of the star system

  - *{event.Mission.expiry}*  - the date and time when the mission expires, as a DateTime object

  - *{event.Mission.expiryseconds}*  - amount of seconds remaining before mission expiration

  - *{event.Mission.faction}*  - the faction sponsoring the mission

  - *{event.Mission.influence}*  - faction influence gained upon successful completion

  - *{event.Mission.invariantTags}*  - invariant tags (altruism, delivery, massacre, etc) describing the mission, as a list

  - *{event.Mission.invariantTags[\<index\>]}* 

  - *{event.Mission.legal}*  - true if the mission is legal

  - *{event.Mission.localisedname}*  - localised name of the mission

  - *{event.Mission.microresource}*  - The localized name of the micro-resource required to complete the mission, as applicable

  - *{event.Mission.MicroResourceDefinition}*  - The micro-resource object for the micro-resource required to complete the mission, as applicable

  - *{event.Mission.MicroResourceDefinition.category}*  - The localized category name

  - *{event.Mission.MicroResourceDefinition.invariantName}*  - The invariant English name.

  - *{event.Mission.MicroResourceDefinition.name}*  - The localized name.

  - *{event.Mission.missionid}*  - the numeric ID of the mission

  - *{event.Mission.name}*  - name of mission

  - *{event.Mission.notes}*  - notes you have recorded about the mission.

  - *{event.Mission.originreturn}*  - true if the commander must return to origin to complete the mission

  - *{event.Mission.originstation}*  - the station in which the mission was accepted

  - *{event.Mission.originsystem}*  - the system in which the mission was accepted

  - *{event.Mission.passengertype}*  - localized type of passengers (celebrity, doctor, etc) in the mission (if applicable)

  - *{event.Mission.passengervips}*  - true if the passengers are VIPs

  - *{event.Mission.passengerwanted}*  - true if the passengers are wanted

  - *{event.Mission.reputation}*  - faction reputation gained upon successful completion

  - *{event.Mission.reward}*  - Credits awarded upon successful completion

  - *{event.Mission.shared}*  - true if the mission is shared

  - *{event.Mission.sourcebody}*  - The body or station where the mission cargo has been found, as applicable

  - *{event.Mission.sourcesystem}*  - The system where the mission cargo has been found, as applicable

  - *{event.Mission.status}*  - localized status (active, complete, failed) of the mission

  - *{event.Mission.tags}*  - localized tags (altruism, delivery, massacre, etc) describing the mission, as a list

  - *{event.Mission.tags[\<index\>]}* 

  - *{event.Mission.target}*  - the target of the mission (if applicable)

  - *{event.Mission.targetfaction}*  - name of the faction of the target of the mission (if applicable)

  - *{event.Mission.targettype}*  - localized type of the target (civilian, pirate, etc) of the mission (if applicable)

  - *{event.Mission.type}*  - Obsolete: `type` has been deprecated in favor of tags

  - *{event.Mission.wing}*  - true if the mission allows wing-mates

  - *{event.missionid}*  - The ID of the mission

  - *{event.name}*  - The name of the mission

  - *{event.passengertype}*  - The type of passengers in the mission (if applicable)

  - *{event.passengervips}*  - True if the passenger is a VIP (if applicable)

  - *{event.passengerwanted}*  - True if the passengers are wanted (if applicable)

  - *{event.reputation}*  - The increase in the commander's reputation with the faction gained when completing this mission, if any

  - *{event.reward}*  - The expected cash reward from the mission

  - *{event.tags}*  - A localized list of mission tags / attributes

  - *{event.tags[\<index\>]}* 

  - *{event.target}*  - Name of the target of the mission (if applicable)

  - *{event.targetfaction}*  - Faction of the target of the mission (if applicable)

  - *{event.targettype}*  - Type of the target of the mission (if applicable)

  - *{event.wing}*  - True if the mission allows wing-mates


To respond to this event in VoiceAttack, create a command entitled ((EDDI mission accepted)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI mission accepted amount}* - The amount of the commodity or micro-resource, passengers, or targets involved in the mission (if applicable)

  - *{TXT:EDDI mission accepted commodity}* - The commodity involved in the mission (if applicable)

  - *{BOOL:EDDI mission accepted communal}* - True if the mission is a community goal

  - *{TXT:EDDI mission accepted destinationstation}* - The destination station for the mission (if applicable)

  - *{TXT:EDDI mission accepted destinationsystem}* - The destination system for the mission (if applicable)

  - *{DATE:EDDI mission accepted expiry}* - The expiry date of the mission

  - *{TXT:EDDI mission accepted faction}* - The faction issuing the mission

  - *{TXT:EDDI mission accepted influence}* - The increase in the faction's influence in the system gained when completing this mission, if any

  - *{INT:EDDI mission accepted invariant tags}* - An unlocalized list of mission tags / attributes

  - *{TXT:EDDI mission accepted invariant tags \<index\>}*

  - *{TXT:EDDI mission accepted localisedname}* - The localised name of the mission

  - *{TXT:EDDI mission accepted microresource}* - The micro-resource (on foot item) involved in the mission (if applicable)

  - *{INT:EDDI mission accepted mission amount}* - The amount of the commodity or micro-resource required to complete the mission.

  - *{BOOL:EDDI mission accepted mission cargodepot}* - true if the mission delivers to a cargo depot

  - *{INT:EDDI mission accepted mission collected}* - The quantity of mission cargo which has been collected at a cargo depot

  - *{TXT:EDDI mission accepted mission commodity}* - The localized name of the commodity required to complete the mission, as applicable

  - *{DEC:EDDI mission accepted mission commodity definition avgprice}* - The latest known average market price for the commodity

  - *{TXT:EDDI mission accepted mission commodity definition category}* - the category of the commodity (e.g. Foods, Machinery, Technology)

  - *{TXT:EDDI mission accepted mission commodity definition category invariant name}* - The invariant English name.

  - *{TXT:EDDI mission accepted mission commodity definition category name}* - The localized name.

  - *{BOOL:EDDI mission accepted mission commodity definition corrosive}* - True if the commodity is known to be corrosive

  - *{TXT:EDDI mission accepted mission commodity definition invariant name}* - The invariant English name.

  - *{TXT:EDDI mission accepted mission commodity definition name}* - The localized name.

  - *{BOOL:EDDI mission accepted mission commodity definition rare}* - True if the commodity is a rare market commodity

  - *{BOOL:EDDI mission accepted mission communal}* - true if the mission is a communnity goal

  - *{DEC:EDDI mission accepted mission communal contribution}* - (for community goals) the amount contributed

  - *{INT:EDDI mission accepted mission communal percentile band}* - (for community goals) the percentile band for your current contributions

  - *{INT:EDDI mission accepted mission communal tier}* - (for community goals) the current award tier

  - *{INT:EDDI mission accepted mission delivered}* - The quantity of mission cargo which has been delivered to a cargo depot

  - *{TXT:EDDI mission accepted mission destinationstation}* - destination station of the mission (if applicable)

  - *{TXT:EDDI mission accepted mission destinationsystem}* - destination system of the mission (if applicable)

  - *{INT:EDDI mission accepted mission destinationsystems}* - list of destination systems for missions with multiple destinations

  - *{DEC:EDDI mission accepted mission destinationsystems \<index\> system address}* - the unique numeric address of the star system

  - *{TXT:EDDI mission accepted mission destinationsystems \<index\> system name}* - the name of the star system

  - *{DEC:EDDI mission accepted mission destinationsystems \<index\> x}* - the x-coordinate of the star system

  - *{DEC:EDDI mission accepted mission destinationsystems \<index\> y}* - the y-coordinate of the star system

  - *{DEC:EDDI mission accepted mission destinationsystems \<index\> z}* - the z-coordinate of the star system

  - *{DATE:EDDI mission accepted mission expiry}* - the date and time when the mission expires, as a DateTime object

  - *{DEC:EDDI mission accepted mission expiryseconds}* - amount of seconds remaining before mission expiration

  - *{TXT:EDDI mission accepted mission faction}* - the faction sponsoring the mission

  - *{TXT:EDDI mission accepted mission influence}* - faction influence gained upon successful completion

  - *{INT:EDDI mission accepted mission invariant tags}* - invariant tags (altruism, delivery, massacre, etc) describing the mission, as a list

  - *{TXT:EDDI mission accepted mission invariant tags \<index\>}*

  - *{BOOL:EDDI mission accepted mission legal}* - true if the mission is legal

  - *{TXT:EDDI mission accepted mission localisedname}* - localised name of the mission

  - *{TXT:EDDI mission accepted mission micro resource definition category}* - The localized category name

  - *{TXT:EDDI mission accepted mission micro resource definition invariant name}* - The invariant English name.

  - *{TXT:EDDI mission accepted mission micro resource definition name}* - The localized name.

  - *{TXT:EDDI mission accepted mission microresource}* - The localized name of the micro-resource required to complete the mission, as applicable

  - *{DEC:EDDI mission accepted mission missionid}* - the numeric ID of the mission

  - *{TXT:EDDI mission accepted mission name}* - name of mission

  - *{TXT:EDDI mission accepted mission notes}* - notes you have recorded about the mission.

  - *{BOOL:EDDI mission accepted mission originreturn}* - true if the commander must return to origin to complete the mission

  - *{TXT:EDDI mission accepted mission originstation}* - the station in which the mission was accepted

  - *{TXT:EDDI mission accepted mission originsystem}* - the system in which the mission was accepted

  - *{TXT:EDDI mission accepted mission passengertype}* - localized type of passengers (celebrity, doctor, etc) in the mission (if applicable)

  - *{BOOL:EDDI mission accepted mission passengervips}* - true if the passengers are VIPs

  - *{BOOL:EDDI mission accepted mission passengerwanted}* - true if the passengers are wanted

  - *{TXT:EDDI mission accepted mission reputation}* - faction reputation gained upon successful completion

  - *{DEC:EDDI mission accepted mission reward}* - Credits awarded upon successful completion

  - *{BOOL:EDDI mission accepted mission shared}* - true if the mission is shared

  - *{TXT:EDDI mission accepted mission sourcebody}* - The body or station where the mission cargo has been found, as applicable

  - *{TXT:EDDI mission accepted mission sourcesystem}* - The system where the mission cargo has been found, as applicable

  - *{TXT:EDDI mission accepted mission status}* - localized status (active, complete, failed) of the mission

  - *{INT:EDDI mission accepted mission tags}* - localized tags (altruism, delivery, massacre, etc) describing the mission, as a list

  - *{TXT:EDDI mission accepted mission tags \<index\>}*

  - *{TXT:EDDI mission accepted mission target}* - the target of the mission (if applicable)

  - *{TXT:EDDI mission accepted mission targetfaction}* - name of the faction of the target of the mission (if applicable)

  - *{TXT:EDDI mission accepted mission targettype}* - localized type of the target (civilian, pirate, etc) of the mission (if applicable)

  - *{TXT:EDDI mission accepted mission type}* - Obsolete: `type` has been deprecated in favor of tags

  - *{BOOL:EDDI mission accepted mission wing}* - true if the mission allows wing-mates

  - *{DEC:EDDI mission accepted missionid}* - The ID of the mission

  - *{TXT:EDDI mission accepted name}* - The name of the mission

  - *{TXT:EDDI mission accepted passengertype}* - The type of passengers in the mission (if applicable)

  - *{BOOL:EDDI mission accepted passengervips}* - True if the passenger is a VIP (if applicable)

  - *{BOOL:EDDI mission accepted passengerwanted}* - True if the passengers are wanted (if applicable)

  - *{TXT:EDDI mission accepted reputation}* - The increase in the commander's reputation with the faction gained when completing this mission, if any

  - *{DEC:EDDI mission accepted reward}* - The expected cash reward from the mission

  - *{INT:EDDI mission accepted tags}* - A localized list of mission tags / attributes

  - *{TXT:EDDI mission accepted tags \<index\>}*

  - *{TXT:EDDI mission accepted target}* - Name of the target of the mission (if applicable)

  - *{TXT:EDDI mission accepted targetfaction}* - Faction of the target of the mission (if applicable)

  - *{TXT:EDDI mission accepted targettype}* - Type of the target of the mission (if applicable)

  - *{BOOL:EDDI mission accepted wing}* - True if the mission allows wing-mates


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

