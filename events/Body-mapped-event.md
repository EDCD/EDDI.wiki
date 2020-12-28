Triggered after mapping a body with the Surface Area Analysis scanner.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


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

  * `probesused` The number of probes used to map the body

  * `efficiencytarget` The efficiency target for the number of probes used to map the body

To respond to this event in VoiceAttack, create a command entitled ((EDDI body mapped)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI body mapped alreadydiscovered}` Whether this body's scan data has already been registered with Universal Cartographics
  * `{BOOL:EDDI body mapped alreadymapped}` Whether this body's map data has already been registered with Universal Cartographics
  * `{TXT:EDDI body mapped atmosphere}` The atmosphere of the body that has been scanned (only available if DSS equipped)
  * `{TXT:EDDI body mapped bodyname}` The name of the body that has been scanned
  * `{DEC:EDDI body mapped density}` The average density of the body, in kg per cubic meter
  * `{DEC:EDDI body mapped densityprobability}` The cumulative probability describing the body's density, relative to other bodies of the same planet type
  * `{DEC:EDDI body mapped distance}` The distance in LS from the main star
  * `{DEC:EDDI body mapped earthmass}` The mass of the body that has been scanned, relative to Earth's mass
  * `{DEC:EDDI body mapped eccentricity}` The orbital eccentricity of the body
  * `{DEC:EDDI body mapped eccentricityprobability}` The cumulative probability describing the body's orbital eccentricity, relative to other bodies of the same planet type
  * `{INT:EDDI body mapped efficiencytarget}` The efficiency target for the number of probes used to map the body
  * `{DEC:EDDI body mapped estimatedvalue}` The estimated value of the current scan
  * `{DEC:EDDI body mapped gravity}` The surface gravity of the body that has been scanned, relative to Earth's gravity
  * `{DEC:EDDI body mapped gravityprobability}` The cumulative probability describing the body's gravity, relative to other bodies of the same planet type
  * `{DEC:EDDI body mapped inclination}` The orbital inclination of the body, in degrees
  * `{DEC:EDDI body mapped inclinationprobability}` The cumulative probability describing the body's orbital inclination, relative to other bodies of the same planet type
  * `{BOOL:EDDI body mapped landable}` True if the body is landable (only available if DSS equipped)
  * `{DEC:EDDI body mapped massprobability}` The cumulative probability describing the body's mass, relative to other bodies of the same planet type
  * `{DEC:EDDI body mapped orbitalperiod}` The number of days taken for a full orbit of the main star
  * `{DEC:EDDI body mapped orbitalperiodprobability}` The cumulative probability describing the body's orbital period, relative to other bodies of the same planettype
  * `{DEC:EDDI body mapped periapsis}` The argument of periapsis of the body, in degrees
  * `{DEC:EDDI body mapped periapsisprobability}` The cumulative probability describing the body's argument of periapsis, relative to other bodies of the same planet type
  * `{TXT:EDDI body mapped planettype}` The type of body that has been scanned (High metal content body etc)
  * `{DEC:EDDI body mapped pressure}` The surface pressure of the body that has been scanned, in Earth atmospheres (only available if DSS equipped)
  * `{DEC:EDDI body mapped pressureprobability}` The cumulative probability describing the body's atmospheric pressure, relative to other bodies of the same planet type
  * `{INT:EDDI body mapped probesused}` The number of probes used to map the body
  * `{DEC:EDDI body mapped radius}` The radius of the body that has been scanned, in kilometres
  * `{DEC:EDDI body mapped radiusprobability}` The cumulative probability describing the body's radius, relative to other bodies of the same planet type
  * `{TXT:EDDI body mapped reserves}` The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)
  * `{DEC:EDDI body mapped rotationalperiod}` The number of days taken for a full rotation
  * `{DEC:EDDI body mapped rotationalperiodprobability}` The cumulative probability describing the body's rotational period, relative to other bodies of the same planettype
  * `{DEC:EDDI body mapped semimajoraxis}` The semi major axis of the body's orbit, in light seconds
  * `{DEC:EDDI body mapped semimajoraxisprobability}` The cumulative probability describing the body's semi-major axis, relative to other bodies of the same planet type
  * `{TXT:EDDI body mapped shortname}` The short name of the body, less the system name
  * `{TXT:EDDI body mapped systemname}` The name of the system containing the scanned body
  * `{DEC:EDDI body mapped temperature}` The surface temperature of the body that has been scanned, in Kelvin (only available if DSS equipped)
  * `{DEC:EDDI body mapped tempprobability}` The cumulative probability describing the body's temperature, relative to other bodies of the same planet type
  * `{TXT:EDDI body mapped terraformstate}` Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)
  * `{BOOL:EDDI body mapped tidallylocked}` True if the body is tidally locked (only available if DSS equipped)
  * `{DEC:EDDI body mapped tilt}` Axial tilt for the body, in degrees (only available if DSS equipped)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

