Triggered when you complete a scan of a planetary body.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `scantype` The type of scan event (AutoScan, Basic, Detailed, NavBeacon, NavBeaconDetail)

  * `bodyname` The name of the body that has been scanned

  * `systemname` The name of the system containing the scanned body

  * `shortname` The short name of the body, less the system name

  * `planettype` The type of body that has been scanned (High metal content body etc)

  * `gravity` The surface gravity of the body that has been scanned, relative to Earth's gravity

  * `gravityprobability` The cumulative probability describing the body's gravity, relative to other bodies of the same planet type

  * `earthmass` The mass of the body that has been scanned, relative to Earth's mass

  * `massprobability` The cumulative probability describing the body's mass, relative to other bodies of the same planet type

  * `radius` The radius of the body that has been scanned, in kilometres

  * `radiusprobability` The cumulative probability describing the body's radius, relative to other bodies of the same planet type

  * `temperature` The surface temperature of the body that has been scanned, in Kelvin (only available if DSS equipped)

  * `tempprobability` The cumulative probability describing the body's temperature, relative to other bodies of the same planet type

  * `pressure` The surface pressure of the body that has been scanned, in Earth atmospheres (only available if DSS equipped)

  * `pressureprobability` The cumulative probability describing the body's atmospheric pressure, relative to other bodies of the same planet type

  * `tidallylocked` True if the body is tidally locked (only available if DSS equipped)

  * `landable` True if the body is landable (only available if DSS equipped)

  * `atmosphere` The atmosphere of the body that has been scanned (only available if DSS equipped)

  * `atmospherecompositions` The composition of the atmosphere of the body that has been scanned (array of AtmosphereComposition objects) (only available if DSS equipped)

  * `solidcompositions` The composition of the body's solids that has been scanned (array of SolidComposition objects) (only available if DSS equipped)

  * `volcanism` The volcanism of the body that has been scanned (only available if DSS equipped)

  * `density` The average density of the body, in kg per cubic meter

  * `densityprobability` The cumulative probability describing the body's density, relative to other bodies of the same planet type

  * `distance` The distance in LS from the main star

  * `orbitalperiod` The number of days taken for a full orbit of the main star

  * `orbitalperiodprobability` The cumulative probability describing the body's orbital period, relative to other bodies of the same planettype

  * `rotationalperiod` The number of days taken for a full rotation

  * `rotationalperiodprobability` The cumulative probability describing the body's rotational period, relative to other bodies of the same planettype

  * `semimajoraxis` The semi major axis of the body's orbit, in light seconds

  * `semimajoraxisprobability` The cumulative probability describing the body's semi-major axis, relative to other bodies of the same planet type

  * `eccentricity` The orbital eccentricity of the body

  * `eccentricityprobability` The cumulative probability describing the body's orbital eccentricity, relative to other bodies of the same planet type

  * `inclination` The orbital inclination of the body, in degrees

  * `inclinationprobability` The cumulative probability describing the body's orbital inclination, relative to other bodies of the same planet type

  * `periapsis` The argument of periapsis of the body, in degrees

  * `periapsisprobability` The cumulative probability describing the body's argument of periapsis, relative to other bodies of the same planet type

  * `rings` A list of the body's rings (as ring objects)

  * `reserves` The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)

  * `materials` A list of materials present on the body that has been scanned

  * `terraformstate` Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)

  * `tilt` Axial tilt for the body, in degrees (only available if DSS equipped)

  * `tiltprobability` The cumulative probability describing the body's orbital tilt, relative to other bodies of the same planet type

  * `estimatedvalue` The estimated value of the current scan

  * `alreadydiscovered` Whether this body's scan data has already been registered with Universal Cartographics

  * `alreadymapped` Whether this body's map data has already been registered with Universal Cartographics

To respond to this event in VoiceAttack, create a command entitled ((EDDI body scanned)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI body scanned alreadydiscovered}` Whether this body's scan data has already been registered with Universal Cartographics
  * `{BOOL:EDDI body scanned alreadymapped}` Whether this body's map data has already been registered with Universal Cartographics
  * `{TXT:EDDI body scanned atmosphere}` The atmosphere of the body that has been scanned (only available if DSS equipped)
  * `{TXT:EDDI body scanned bodyname}` The name of the body that has been scanned
  * `{DEC:EDDI body scanned density}` The average density of the body, in kg per cubic meter
  * `{DEC:EDDI body scanned densityprobability}` The cumulative probability describing the body's density, relative to other bodies of the same planet type
  * `{DEC:EDDI body scanned distance}` The distance in LS from the main star
  * `{DEC:EDDI body scanned earthmass}` The mass of the body that has been scanned, relative to Earth's mass
  * `{DEC:EDDI body scanned eccentricity}` The orbital eccentricity of the body
  * `{DEC:EDDI body scanned eccentricityprobability}` The cumulative probability describing the body's orbital eccentricity, relative to other bodies of the same planet type
  * `{DEC:EDDI body scanned estimatedvalue}` The estimated value of the current scan
  * `{DEC:EDDI body scanned gravity}` The surface gravity of the body that has been scanned, relative to Earth's gravity
  * `{DEC:EDDI body scanned gravityprobability}` The cumulative probability describing the body's gravity, relative to other bodies of the same planet type
  * `{DEC:EDDI body scanned inclination}` The orbital inclination of the body, in degrees
  * `{DEC:EDDI body scanned inclinationprobability}` The cumulative probability describing the body's orbital inclination, relative to other bodies of the same planet type
  * `{BOOL:EDDI body scanned landable}` True if the body is landable (only available if DSS equipped)
  * `{DEC:EDDI body scanned massprobability}` The cumulative probability describing the body's mass, relative to other bodies of the same planet type
  * `{DEC:EDDI body scanned orbitalperiod}` The number of days taken for a full orbit of the main star
  * `{DEC:EDDI body scanned orbitalperiodprobability}` The cumulative probability describing the body's orbital period, relative to other bodies of the same planettype
  * `{DEC:EDDI body scanned periapsis}` The argument of periapsis of the body, in degrees
  * `{DEC:EDDI body scanned periapsisprobability}` The cumulative probability describing the body's argument of periapsis, relative to other bodies of the same planet type
  * `{TXT:EDDI body scanned planettype}` The type of body that has been scanned (High metal content body etc)
  * `{DEC:EDDI body scanned pressure}` The surface pressure of the body that has been scanned, in Earth atmospheres (only available if DSS equipped)
  * `{DEC:EDDI body scanned pressureprobability}` The cumulative probability describing the body's atmospheric pressure, relative to other bodies of the same planet type
  * `{DEC:EDDI body scanned radius}` The radius of the body that has been scanned, in kilometres
  * `{DEC:EDDI body scanned radiusprobability}` The cumulative probability describing the body's radius, relative to other bodies of the same planet type
  * `{TXT:EDDI body scanned reserves}` The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)
  * `{DEC:EDDI body scanned rotationalperiod}` The number of days taken for a full rotation
  * `{DEC:EDDI body scanned rotationalperiodprobability}` The cumulative probability describing the body's rotational period, relative to other bodies of the same planettype
  * `{TXT:EDDI body scanned scantype}` The type of scan event (AutoScan, Basic, Detailed, NavBeacon, NavBeaconDetail)
  * `{DEC:EDDI body scanned semimajoraxis}` The semi major axis of the body's orbit, in light seconds
  * `{DEC:EDDI body scanned semimajoraxisprobability}` The cumulative probability describing the body's semi-major axis, relative to other bodies of the same planet type
  * `{TXT:EDDI body scanned shortname}` The short name of the body, less the system name
  * `{TXT:EDDI body scanned systemname}` The name of the system containing the scanned body
  * `{DEC:EDDI body scanned temperature}` The surface temperature of the body that has been scanned, in Kelvin (only available if DSS equipped)
  * `{DEC:EDDI body scanned tempprobability}` The cumulative probability describing the body's temperature, relative to other bodies of the same planet type
  * `{TXT:EDDI body scanned terraformstate}` Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)
  * `{BOOL:EDDI body scanned tidallylocked}` True if the body is tidally locked (only available if DSS equipped)
  * `{DEC:EDDI body scanned tilt}` Axial tilt for the body, in degrees (only available if DSS equipped)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

