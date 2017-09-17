Triggered when you complete a scan of a belt.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the belt that has been scanned

  * `distancefromarrival` The distance in LS from the main star

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI belt scanned distancefromarrival}` The distance in LS from the main star
  * `{TXT:EDDI belt scanned name}` The name of the belt that has been scanned

