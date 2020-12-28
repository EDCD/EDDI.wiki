Triggered when your exploration rank increases.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `rating` The commander's new exploration rating

To respond to this event in VoiceAttack, create a command entitled ((EDDI exploration promotion)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI exploration promotion rating}` The commander's new exploration rating


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

