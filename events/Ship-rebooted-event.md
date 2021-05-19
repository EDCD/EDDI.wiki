Triggered when you run reboot/repair on your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `modules` The localized module names that have been repaired

  * `modules_invariant` The invariant module names that have been repaired

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship rebooted)). The event information can be accessed using the following VoiceAttack variables




For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

