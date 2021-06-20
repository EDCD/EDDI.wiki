Triggered when the commander's location is reported, usually when they reload their game..

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyname}*  - The nearest body to the commander

  - *{event.bodytype}*  - The type of the nearest body to the commander

  - *{event.distancefromstar}*  - The distance of the nearest body (when close) from the main star

  - *{event.docked}*  - True if the commander is docked

  - *{event.economy}*  - The economy of the system in which the commander resides

  - *{event.economy2}*  - The secondary economy of the system in which the commander resides, if any

  - *{event.latitude}*  - The latitude of the commander (if on the ground)

  - *{event.longitude}*  - The longitude of the commander (if on the ground)

  - *{event.marketId}*  - The market ID of the station at which the commander is docked

  - *{event.population}*  - The population of the system to which the commander has jumped

  - *{event.power}*  - (Only when pledged) The powerplay power exerting influence over the star system. If the star system is `Contested`, this will be empty

  - *{event.powerstate}*  - (Only when pledged) The state of powerplay efforts within the star system

  - *{event.security}*  - The security of the system in which the commander resides

  - *{event.station}*  - The name of the station at which the commander is docked

  - *{event.stationallegiance}*  - The super power allegiance of the station, if the commander is docked

  - *{event.stationfaction}*  - The faction controlling the station, if the commander is docked

  - *{event.stationgovernment}*  - The government of the station, if the commander is docked

  - *{event.stationstate}*  - The state of the faction controlling the station, if the commander is docked

  - *{event.stationtype}*  - The type of the station at which the commander is docked

  - *{event.systemallegiance}*  - The super power allegiance of the star system in which the commander is located

  - *{event.systemfaction}*  - The faction controlling the system in which the commander is located

  - *{event.systemgovernment}*  - The government of the system in which the commander is located

  - *{event.systemname}*  - The name of the system in which the commander is located

  - *{event.systemstate}*  - The state of the faction controlling the system in which the commander is located

  - *{event.x}*  - The X co-ordinate of the system in which the commander is located

  - *{event.y}*  - The Y co-ordinate of the system in which the commander is located

  - *{event.z}*  - The Z co-ordinate of the system in which the commander is located


To respond to this event in VoiceAttack, create a command entitled ((EDDI location)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI location bodyname}*  - The nearest body to the commander

  - *{TXT:EDDI location bodytype}*  - The type of the nearest body to the commander

  - *{DEC:EDDI location distancefromstar}*  - The distance of the nearest body (when close) from the main star

  - *{BOOL:EDDI location docked}*  - True if the commander is docked

  - *{TXT:EDDI location economy}*  - The economy of the system in which the commander resides

  - *{TXT:EDDI location economy2}*  - The secondary economy of the system in which the commander resides, if any

  - *{DEC:EDDI location latitude}*  - The latitude of the commander (if on the ground)

  - *{DEC:EDDI location longitude}*  - The longitude of the commander (if on the ground)

  - *{DEC:EDDI location market id}*  - The market ID of the station at which the commander is docked

  - *{DEC:EDDI location population}*  - The population of the system to which the commander has jumped

  - *{TXT:EDDI location power}*  - (Only when pledged) The powerplay power exerting influence over the star system. If the star system is `Contested`, this will be empty

  - *{TXT:EDDI location powerstate}*  - (Only when pledged) The state of powerplay efforts within the star system

  - *{TXT:EDDI location security}*  - The security of the system in which the commander resides

  - *{TXT:EDDI location station}*  - The name of the station at which the commander is docked

  - *{TXT:EDDI location stationallegiance}*  - The super power allegiance of the station, if the commander is docked

  - *{TXT:EDDI location stationfaction}*  - The faction controlling the station, if the commander is docked

  - *{TXT:EDDI location stationgovernment}*  - The government of the station, if the commander is docked

  - *{TXT:EDDI location stationstate}*  - The state of the faction controlling the station, if the commander is docked

  - *{TXT:EDDI location stationtype}*  - The type of the station at which the commander is docked

  - *{TXT:EDDI location systemallegiance}*  - The super power allegiance of the star system in which the commander is located

  - *{TXT:EDDI location systemfaction}*  - The faction controlling the system in which the commander is located

  - *{TXT:EDDI location systemgovernment}*  - The government of the system in which the commander is located

  - *{TXT:EDDI location systemname}*  - The name of the system in which the commander is located

  - *{TXT:EDDI location systemstate}*  - The state of the faction controlling the system in which the commander is located

  - *{DEC:EDDI location x}*  - The X co-ordinate of the system in which the commander is located

  - *{DEC:EDDI location y}*  - The Y co-ordinate of the system in which the commander is located

  - *{DEC:EDDI location z}*  - The Z co-ordinate of the system in which the commander is located


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

