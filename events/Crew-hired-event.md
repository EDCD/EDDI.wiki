Triggered when you hire crew.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the crewmember being hired

  * `crewid` The ID of the crewmember being hired

  * `faction` The faction of the crewmember being hired

  * `price` The price of the crewmember being hired

  * `combatrating` The combat rating of the crewmember being hired

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew hired)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI crew hired combatrating}` The combat rating of the crewmember being hired
  * `{DEC:EDDI crew hired crewid}` The ID of the crewmember being hired
  * `{TXT:EDDI crew hired faction}` The faction of the crewmember being hired
  * `{TXT:EDDI crew hired name}` The name of the crewmember being hired
  * `{DEC:EDDI crew hired price}` The price of the crewmember being hired


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

