Triggered when you complete a scan of a stellar body.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the star that has been scanned

  * `chromaticity` The apparent colour of the star that has been scanned

  * `stellarclass` The stellar class of the star that has been scanned (O, G, etc)

  * `solarmass` The mass of the star that has been scanned, relative to Sol's mass

  * `massprobability` The probablility of finding a star of this class with this mass

  * `radius` The radius of the star that has been scanned, in metres

  * `solarradius` The radius of the star that has been scanned, compared to Sol

  * `radiusprobability` The probablility of finding a star of this class with this radius

  * `absolutemagnitude` The absolute (bolometric) magnitude of the star that has been scanned

  * `luminosity` The luminosity of the star that has been scanned

  * `luminosityclass` The luminosity class of the star that has been scanned

  * `tempprobability` The probablility of finding a star of this class with this temperature

  * `age` The age of the star that has been scanned, in millions of years

  * `ageprobability` The probablility of finding a star of this class with this age

  * `temperature` The temperature of the star that has been scanned

  * `distancefromarrival` The distance in LS from the main star

  * `orbitalperiod` The number of seconds taken for a full orbit of the main star

  * `rotationperiod` The number of seconds taken for a full rotation

  * `semimajoraxis` 

  * `eccentricity` 

  * `orbitalinclination` 

  * `periapsis` 

  * `rings` The star's rings

  * `estimatedvalue` The estimated value of the current scan

  * `estimatedhabzoneinner` The estimated inner radius of the habitable zone of the scanned star, in light seconds, not considering other stars in the system

  * `estimatedhabzoneouter` The estimated outer radius of the habitable zone of the scanned star, in light seconds, not considering other stars in the system

When using this event in VoiceAttack the information about this event is available as follows


<<<<<<< HEAD
  * `{DEC:EDDI star scanned absolutemagnitude}` The absolute (bolometric) magnitude of the star that has been scanned
=======
  * `{DEC:EDDI star scanned absolutemagnitude}` The absolute magnitude of the star that has been scanned
>>>>>>> dafb036de9f5eaadbd649264c6d33a6943276330
  * `{DEC:EDDI star scanned age}` The age of the star that has been scanned, in millions of years
  * `{DEC:EDDI star scanned ageprobability}` The probablility of finding a star of this class with this age
  * `{TXT:EDDI star scanned chromaticity}` The apparent colour of the star that has been scanned
  * `{DEC:EDDI star scanned distancefromarrival}` The distance in LS from the main star
  * `{DEC:EDDI star scanned eccentricity}` 
  * `{DEC:EDDI star scanned estimatedhabzoneinner}` The estimated inner radius of the habitable zone of the scanned star, in light seconds, not considering other stars in the system
  * `{DEC:EDDI star scanned estimatedhabzoneouter}` The estimated outer radius of the habitable zone of the scanned star, in light seconds, not considering other stars in the system
  * `{DEC:EDDI star scanned estimatedvalue}` The estimated value of the current scan
  * `{DEC:EDDI star scanned luminosity}` The luminosity of the star that has been scanned
  * `{TXT:EDDI star scanned luminosityclass}` The luminosity class of the star that has been scanned
  * `{DEC:EDDI star scanned massprobability}` The probablility of finding a star of this class with this mass
  * `{TXT:EDDI star scanned name}` The name of the star that has been scanned
  * `{DEC:EDDI star scanned orbitalinclination}` 
  * `{DEC:EDDI star scanned orbitalperiod}` The number of seconds taken for a full orbit of the main star
  * `{DEC:EDDI star scanned periapsis}` 
  * `{DEC:EDDI star scanned radius}` The radius of the star that has been scanned, in metres
  * `{DEC:EDDI star scanned radiusprobability}` The probablility of finding a star of this class with this radius
  * `{DEC:EDDI star scanned rotationperiod}` The number of seconds taken for a full rotation
  * `{DEC:EDDI star scanned semimajoraxis}` 
  * `{DEC:EDDI star scanned solarmass}` The mass of the star that has been scanned, relative to Sol's mass
  * `{DEC:EDDI star scanned solarradius}` The radius of the star that has been scanned, compared to Sol
  * `{TXT:EDDI star scanned stellarclass}` The stellar class of the star that has been scanned (O, G, etc)
  * `{DEC:EDDI star scanned temperature}` The temperature of the star that has been scanned
  * `{DEC:EDDI star scanned tempprobability}` The probablility of finding a star of this class with this temperature

