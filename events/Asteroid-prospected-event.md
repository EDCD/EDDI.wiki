Triggered when using a prospecting drone.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodities` A list of `CommodityPresence` objects describing the contents of the asteroid (each with properties of `commodity` and `percentage`)

  * `materialcontent` The material content of the asteroid (high, medium, or low)

  * `remaining` The percentage of the asteroid's contents which remain available for surface mining

  * `motherlode` The asteroid's motherlode (if any)

To respond to this event in VoiceAttack, create a command entitled ((EDDI asteroid prospected)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI asteroid prospected materialcontent}` The material content of the asteroid (high, medium, or low)
  * `{TXT:EDDI asteroid prospected motherlode}` The asteroid's motherlode (if any)
  * `{DEC:EDDI asteroid prospected remaining}` The percentage of the asteroid's contents which remain available for surface mining


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

