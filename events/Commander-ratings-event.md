Triggered when your ratings are reported.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `combat` The commander's combat rating

  * `trading` The commander's trading rating

  * `exploration` The commander's exploration rating

  * `cqc` The commander's CQC rating

  * `empire` The commander's empire rating

  * `federation` The commander's federation rating

  * `mercenary` The commander's mercenary rating

  * `exobiologist` The commander's exobiologist rating

To respond to this event in VoiceAttack, create a command entitled ((EDDI commander ratings)). The event information can be accessed using the following VoiceAttack variables




For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

