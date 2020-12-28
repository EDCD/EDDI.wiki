Triggered when selecting a star system to jump to.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `system` The name of the destination system

  * `remainingjumpsinroute` The remaining number of jumps in the current route

  * `starclass` The primary star's class

To respond to this event in VoiceAttack, create a command entitled ((EDDI next jump)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI next jump remainingjumpsinroute}` The remaining number of jumps in the current route
  * `{TXT:EDDI next jump starclass}` The primary star's class
  * `{TXT:EDDI next jump system}` The name of the destination system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

