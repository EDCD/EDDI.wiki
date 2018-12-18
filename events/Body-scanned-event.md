Triggered when you complete a scan of a planetary body.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the body that has been scanned

  * `systemname` The name of the system containing the scanned body

  * `shortname` The short name of the body, less the system name

  * `bodyclass` The class of the body that has been scanned (High metal content body etc)

  * `gravity` The surface gravity of the body that has been scanned, relative to Earth's gravity

  * `earthmass` The mass of the body that has been scanned, relative to Earth's mass

  * `radius` The radius of the body that has been scanned, in kilometres

  * `temperature` The surface temperature of the body that has been scanned, in Kelvin (only available if DSS equipped)

  * `pressure` The surface pressure of the body that has been scanned, in Earth atmospheres (only available if DSS equipped)

  * `tidallylocked` True if the body is tidally locked (only available if DSS equipped)

  * `landable` True if the body is landable (only available if DSS equipped)

  * `atmosphere` The atmosphere of the body that has been scanned (only available if DSS equipped)

  * `atmospherecomposition` The composition of the atmosphere of the body that has been scanned (only available if DSS equipped)

  * `solidcomposition` The composition of the body's solids that has been scanned (only available if DSS equipped)

  * `volcanism` The volcanism of the body that has been scanned (only available if DSS equipped)

  * `distancefromarrival` The distance in LS from the main star

  * `orbitalperiod` The number of days taken for a full orbit of the main star

  * `rotationperiod` The number of days taken for a full rotation

  * `semimajoraxis` The semi major axis of the body's orbit, in light seconds

  * `eccentricity` The orbital eccentricity of the body

  * `orbitalinclination` The orbital inclination of the body, in degrees

  * `periapsis` The argument of periapsis of the body, in degrees

  * `rings` A list of the body's rings (as ring objects)

  * `reserves` The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)

  * `materials` A list of materials present on the body that has been scanned

  * `terraformstate` Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)

  * `axialtilt` Axial tilt for the body, in degrees (only available if DSS equipped)

  * `estimatedvalue` The estimated value of the current scan

To respond to this event in VoiceAttack, create a command entitled ((EDDI body scanned)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI body scanned atmosphere}` The atmosphere of the body that has been scanned (only available if DSS equipped)
  * `{DEC:EDDI body scanned axialtilt}` Axial tilt for the body, in degrees (only available if DSS equipped)
  * `{TXT:EDDI body scanned bodyclass}` The class of the body that has been scanned (High metal content body etc)
  * `{DEC:EDDI body scanned distancefromarrival}` The distance in LS from the main star
  * `{DEC:EDDI body scanned earthmass}` The mass of the body that has been scanned, relative to Earth's mass
  * `{DEC:EDDI body scanned eccentricity}` The orbital eccentricity of the body
  * `{DEC:EDDI body scanned estimatedvalue}` The estimated value of the current scan
  * `{DEC:EDDI body scanned gravity}` The surface gravity of the body that has been scanned, relative to Earth's gravity
  * `{BOOL:EDDI body scanned landable}` True if the body is landable (only available if DSS equipped)
  * `{TXT:EDDI body scanned name}` The name of the body that has been scanned
  * `{DEC:EDDI body scanned orbitalinclination}` The orbital inclination of the body, in degrees
  * `{DEC:EDDI body scanned orbitalperiod}` The number of days taken for a full orbit of the main star
  * `{DEC:EDDI body scanned periapsis}` The argument of periapsis of the body, in degrees
  * `{DEC:EDDI body scanned pressure}` The surface pressure of the body that has been scanned, in Earth atmospheres (only available if DSS equipped)
  * `{DEC:EDDI body scanned radius}` The radius of the body that has been scanned, in kilometres
  * `{TXT:EDDI body scanned reserves}` The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)
  * `{DEC:EDDI body scanned rotationperiod}` The number of days taken for a full rotation
  * `{DEC:EDDI body scanned semimajoraxis}` The semi major axis of the body's orbit, in light seconds
  * `{TXT:EDDI body scanned shortname}` The short name of the body, less the system name
  * `{TXT:EDDI body scanned systemname}` The name of the system containing the scanned body
  * `{DEC:EDDI body scanned temperature}` The surface temperature of the body that has been scanned, in Kelvin (only available if DSS equipped)
  * `{TXT:EDDI body scanned terraformstate}` Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)
  * `{BOOL:EDDI body scanned tidallylocked}` True if the body is tidally locked (only available if DSS equipped)

