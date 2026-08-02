Triggered after mapping a body with the Surface Area Analysis scanner.

Where values are indexed (the compartments on a ship for example), the index will be represented by '*\<index\>*'.
For VoiceAttack, a variable with the root name of the indexed array shall identify the total number of entries in the array. For example, if compartments 1 and 2 are available then the value of the corresponding 'compartments' variable will be 2.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.alreadydiscovered}*  - Whether this body's scan data has already been registered with Universal Cartographics

  - *{event.alreadymapped}*  - Whether this body's map data has already been registered with Universal Cartographics

  - *{event.atmosphere}*  - The atmosphere of the body that has been mapped (only available if DSS equipped)

  - *{event.atmospherecompositions}*  - The composition of the atmosphere of the body that has been mapped (array of objects) (only available if DSS equipped)

  - *{event.atmospherecompositions[\<index\>].composition}*  - an element in the composition of the atmosphere (Ammonia, Nitrogen, Oxygen, Hydrogen, etc.)

  - *{event.atmospherecompositions[\<index\>].invariantName}*  - The invariant English name.

  - *{event.atmospherecompositions[\<index\>].name}*  - The localized name.

  - *{event.atmospherecompositions[\<index\>].percent}*  - percent share of the element in the atmosphere

  - *{event.bodyId}*  - The numeric ID of the body that has been mapped

  - *{event.bodyname}*  - The name of the body that has been mapped

  - *{event.bodytype}*  - The body type of the body that has been mapped (e.g. 'Planet', 'Moon', 'Star' etc.)

  - *{event.density}*  - The average density of the body, in kg per cubic meter

  - *{event.densityprobability}*  - The cumulative probability describing the body's density, relative to other bodies of the same planet type

  - *{event.distance}*  - The distance in LS from the main star

  - *{event.earthmass}*  - The mass of the body that has been mapped, relative to Earth's mass

  - *{event.eccentricity}*  - The orbital eccentricity of the body

  - *{event.eccentricityprobability}*  - The cumulative probability describing the body's orbital eccentricity, relative to other bodies of the same planet type

  - *{event.efficiencytarget}*  - The efficiency target for the number of probes used to map the body

  - *{event.estimatedvalue}*  - The estimated value of the current scan

  - *{event.gravity}*  - The surface gravity of the body that has been mapped, relative to Earth's gravity

  - *{event.gravityprobability}*  - The cumulative probability describing the body's gravity, relative to other bodies of the same planet type

  - *{event.inclination}*  - The orbital inclination of the body, in degrees

  - *{event.inclinationprobability}*  - The cumulative probability describing the body's orbital inclination, relative to other bodies of the same planet type

  - *{event.landable}*  - True if the body is landable (only available if DSS equipped)

  - *{event.massprobability}*  - The cumulative probability describing the body's mass, relative to other bodies of the same planet type

  - *{event.materials}*  - A list of materials present on the body that has been mapped

  - *{event.materials[\<index\>].category}*  - the material's localized category

  - *{event.materials[\<index\>].name}*  - the material's localized name

  - *{event.materials[\<index\>].percentage}*  - the percentage of the material

  - *{event.materials[\<index\>].rarity}*  - the material's localized rarity

  - *{event.orbitalperiod}*  - The number of days taken for a full orbit of the main star

  - *{event.orbitalperiodprobability}*  - The cumulative probability describing the body's orbital period, relative to other bodies of the same planettype

  - *{event.periapsis}*  - The argument of periapsis of the body, in degrees

  - *{event.periapsisprobability}*  - The cumulative probability describing the body's argument of periapsis, relative to other bodies of the same planet type

  - *{event.planettype}*  - The type of body that has been mapped (High metal content body etc)

  - *{event.pressure}*  - The surface pressure of the body that has been mapped, in Earth atmospheres (only available if DSS equipped)

  - *{event.pressureprobability}*  - The cumulative probability describing the body's atmospheric pressure, relative to other bodies of the same planet type

  - *{event.probesused}*  - The number of probes used to map the body

  - *{event.radius}*  - The radius of the body that has been mapped, in kilometres

  - *{event.radiusprobability}*  - The cumulative probability describing the body's radius, relative to other bodies of the same planet type

  - *{event.reserves}*  - The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)

  - *{event.rings}*  - A list of the body's rings (as ring objects)

  - *{event.rings[\<index\>].composition}*  - the composition of the ring

  - *{event.rings[\<index\>].hotspots}*  - a list of ring hotspots (as objects with properties 'commodity' and 'amount'), available for mapped rings only

  - *{event.rings[\<index\>].hotspots[\<index\>].amount}*  - amount

  - *{event.rings[\<index\>].hotspots[\<index\>].commodity}*  - localized commodity name

  - *{event.rings[\<index\>].innerradius}*  - the inner radius of the ring, in km

  - *{event.rings[\<index\>].mapped}*  - a DateTime value that is set when the ring is mapped and unset otherwise.

  - *{event.rings[\<index\>].mass}*  - the mass of the ring, in megatons

  - *{event.rings[\<index\>].name}*  - the name of the ring

  - *{event.rings[\<index\>].outerradius}*  - the outer radius of the ring, in km

  - *{event.rotationalperiod}*  - The number of days taken for a full rotation

  - *{event.rotationalperiodprobability}*  - The cumulative probability describing the body's rotational period, relative to other bodies of the same planettype

  - *{event.semimajoraxis}*  - The semi major axis of the body's orbit, in light seconds

  - *{event.semimajoraxisprobability}*  - The cumulative probability describing the body's semi-major axis, relative to other bodies of the same planet type

  - *{event.shortname}*  - The short name of the body, less the system name

  - *{event.solidcompositions}*  - The composition of the body's solids that has been mapped (array of objects) (only available if DSS equipped)

  - *{event.solidcompositions[\<index\>].composition}*  - an solid type in the composition of the body (Ice, Rock, or Metal)

  - *{event.solidcompositions[\<index\>].invariantName}*  - The invariant English name.

  - *{event.solidcompositions[\<index\>].name}*  - The localized name.

  - *{event.solidcompositions[\<index\>].percent}*  - percent share of the element in the solid body

  - *{event.systemAddress}*  - The numeric system address of the system containing the mapped body

  - *{event.systemname}*  - The name of the system containing the mapped body

  - *{event.temperature}*  - The surface temperature of the body that has been mapped, in Kelvin (only available if DSS equipped)

  - *{event.tempprobability}*  - The cumulative probability describing the body's temperature, relative to other bodies of the same planet type

  - *{event.terraformstate}*  - Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)

  - *{event.tidallylocked}*  - True if the body is tidally locked (only available if DSS equipped)

  - *{event.tilt}*  - Axial tilt for the body, in degrees (only available if DSS equipped)

  - *{event.tiltprobability}*  - The cumulative probability describing the body's orbital tilt, relative to other bodies of the same planet type

  - *{event.volcanism}*  - The volcanism of the body that has been mapped (only available if DSS equipped)

  - *{event.volcanism.amount}*  - the localized amount of volcanism ("Major", "Minor" or nothing)

  - *{event.volcanism.composition}*  - the localized composition of the volcanism (Iron, Carbon dioxide, Nitrogen etc.)

  - *{event.volcanism.invariantAmount}*  - the invariant amount of volcanism ("Major", "Minor" or nothing)

  - *{event.volcanism.invariantComposition}*  - the invariant composition of the volcanism (Iron, Carbon dioxide, Nitrogen etc.)

  - *{event.volcanism.invariantType}*  - the invariant type of volcanism: either "Geysers" or "Magma"

  - *{event.volcanism.type}*  - the localized type of volcanism: either "Geysers" or "Magma"


To respond to this event in VoiceAttack, create a command entitled ((EDDI body mapped)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI body mapped alreadydiscovered}* - Whether this body's scan data has already been registered with Universal Cartographics

  - *{BOOL:EDDI body mapped alreadymapped}* - Whether this body's map data has already been registered with Universal Cartographics

  - *{TXT:EDDI body mapped atmosphere}* - The atmosphere of the body that has been mapped (only available if DSS equipped)

  - *{INT:EDDI body mapped atmospherecompositions}* - The composition of the atmosphere of the body that has been mapped (array of objects) (only available if DSS equipped)

  - *{TXT:EDDI body mapped atmospherecompositions \<index\> composition}* - an element in the composition of the atmosphere (Ammonia, Nitrogen, Oxygen, Hydrogen, etc.)

  - *{TXT:EDDI body mapped atmospherecompositions \<index\> invariant name}* - The invariant English name.

  - *{TXT:EDDI body mapped atmospherecompositions \<index\> name}* - The localized name.

  - *{DEC:EDDI body mapped atmospherecompositions \<index\> percent}* - percent share of the element in the atmosphere

  - *{DEC:EDDI body mapped body id}* - The numeric ID of the body that has been mapped

  - *{TXT:EDDI body mapped bodyname}* - The name of the body that has been mapped

  - *{TXT:EDDI body mapped bodytype}* - The body type of the body that has been mapped (e.g. 'Planet', 'Moon', 'Star' etc.)

  - *{DEC:EDDI body mapped density}* - The average density of the body, in kg per cubic meter

  - *{DEC:EDDI body mapped densityprobability}* - The cumulative probability describing the body's density, relative to other bodies of the same planet type

  - *{DEC:EDDI body mapped distance}* - The distance in LS from the main star

  - *{DEC:EDDI body mapped earthmass}* - The mass of the body that has been mapped, relative to Earth's mass

  - *{DEC:EDDI body mapped eccentricity}* - The orbital eccentricity of the body

  - *{DEC:EDDI body mapped eccentricityprobability}* - The cumulative probability describing the body's orbital eccentricity, relative to other bodies of the same planet type

  - *{INT:EDDI body mapped efficiencytarget}* - The efficiency target for the number of probes used to map the body

  - *{DEC:EDDI body mapped estimatedvalue}* - The estimated value of the current scan

  - *{DEC:EDDI body mapped gravity}* - The surface gravity of the body that has been mapped, relative to Earth's gravity

  - *{DEC:EDDI body mapped gravityprobability}* - The cumulative probability describing the body's gravity, relative to other bodies of the same planet type

  - *{DEC:EDDI body mapped inclination}* - The orbital inclination of the body, in degrees

  - *{DEC:EDDI body mapped inclinationprobability}* - The cumulative probability describing the body's orbital inclination, relative to other bodies of the same planet type

  - *{BOOL:EDDI body mapped landable}* - True if the body is landable (only available if DSS equipped)

  - *{DEC:EDDI body mapped massprobability}* - The cumulative probability describing the body's mass, relative to other bodies of the same planet type

  - *{INT:EDDI body mapped materials}* - A list of materials present on the body that has been mapped

  - *{TXT:EDDI body mapped materials \<index\> category}* - the material's localized category

  - *{TXT:EDDI body mapped materials \<index\> name}* - the material's localized name

  - *{DEC:EDDI body mapped materials \<index\> percentage}* - the percentage of the material

  - *{TXT:EDDI body mapped materials \<index\> rarity}* - the material's localized rarity

  - *{DEC:EDDI body mapped orbitalperiod}* - The number of days taken for a full orbit of the main star

  - *{DEC:EDDI body mapped orbitalperiodprobability}* - The cumulative probability describing the body's orbital period, relative to other bodies of the same planettype

  - *{DEC:EDDI body mapped periapsis}* - The argument of periapsis of the body, in degrees

  - *{DEC:EDDI body mapped periapsisprobability}* - The cumulative probability describing the body's argument of periapsis, relative to other bodies of the same planet type

  - *{TXT:EDDI body mapped planettype}* - The type of body that has been mapped (High metal content body etc)

  - *{DEC:EDDI body mapped pressure}* - The surface pressure of the body that has been mapped, in Earth atmospheres (only available if DSS equipped)

  - *{DEC:EDDI body mapped pressureprobability}* - The cumulative probability describing the body's atmospheric pressure, relative to other bodies of the same planet type

  - *{INT:EDDI body mapped probesused}* - The number of probes used to map the body

  - *{DEC:EDDI body mapped radius}* - The radius of the body that has been mapped, in kilometres

  - *{DEC:EDDI body mapped radiusprobability}* - The cumulative probability describing the body's radius, relative to other bodies of the same planet type

  - *{TXT:EDDI body mapped reserves}* - The level of reserves in the rings if applicable (Pristine/Major/Common/Low/Depleted)

  - *{INT:EDDI body mapped rings}* - A list of the body's rings (as ring objects)

  - *{TXT:EDDI body mapped rings \<index\> composition}* - the composition of the ring

  - *{INT:EDDI body mapped rings \<index\> hotspots}* - a list of ring hotspots (as objects with properties 'commodity' and 'amount'), available for mapped rings only

  - *{INT:EDDI body mapped rings \<index\> hotspots \<index\> amount}* - amount

  - *{TXT:EDDI body mapped rings \<index\> hotspots \<index\> commodity}* - localized commodity name

  - *{DEC:EDDI body mapped rings \<index\> innerradius}* - the inner radius of the ring, in km

  - *{DATE:EDDI body mapped rings \<index\> mapped}* - a DateTime value that is set when the ring is mapped and unset otherwise.

  - *{DEC:EDDI body mapped rings \<index\> mass}* - the mass of the ring, in megatons

  - *{TXT:EDDI body mapped rings \<index\> name}* - the name of the ring

  - *{DEC:EDDI body mapped rings \<index\> outerradius}* - the outer radius of the ring, in km

  - *{DEC:EDDI body mapped rotationalperiod}* - The number of days taken for a full rotation

  - *{DEC:EDDI body mapped rotationalperiodprobability}* - The cumulative probability describing the body's rotational period, relative to other bodies of the same planettype

  - *{DEC:EDDI body mapped semimajoraxis}* - The semi major axis of the body's orbit, in light seconds

  - *{DEC:EDDI body mapped semimajoraxisprobability}* - The cumulative probability describing the body's semi-major axis, relative to other bodies of the same planet type

  - *{TXT:EDDI body mapped shortname}* - The short name of the body, less the system name

  - *{INT:EDDI body mapped solidcompositions}* - The composition of the body's solids that has been mapped (array of objects) (only available if DSS equipped)

  - *{TXT:EDDI body mapped solidcompositions \<index\> composition}* - an solid type in the composition of the body (Ice, Rock, or Metal)

  - *{TXT:EDDI body mapped solidcompositions \<index\> invariant name}* - The invariant English name.

  - *{TXT:EDDI body mapped solidcompositions \<index\> name}* - The localized name.

  - *{DEC:EDDI body mapped solidcompositions \<index\> percent}* - percent share of the element in the solid body

  - *{DEC:EDDI body mapped system address}* - The numeric system address of the system containing the mapped body

  - *{TXT:EDDI body mapped systemname}* - The name of the system containing the mapped body

  - *{DEC:EDDI body mapped temperature}* - The surface temperature of the body that has been mapped, in Kelvin (only available if DSS equipped)

  - *{DEC:EDDI body mapped tempprobability}* - The cumulative probability describing the body's temperature, relative to other bodies of the same planet type

  - *{TXT:EDDI body mapped terraformstate}* - Whether the body can be, is in the process of, or has been terraformed (only available if DSS equipped)

  - *{BOOL:EDDI body mapped tidallylocked}* - True if the body is tidally locked (only available if DSS equipped)

  - *{DEC:EDDI body mapped tilt}* - Axial tilt for the body, in degrees (only available if DSS equipped)

  - *{DEC:EDDI body mapped tiltprobability}* - The cumulative probability describing the body's orbital tilt, relative to other bodies of the same planet type

  - *{TXT:EDDI body mapped volcanism amount}* - the localized amount of volcanism ("Major", "Minor" or nothing)

  - *{TXT:EDDI body mapped volcanism composition}* - the localized composition of the volcanism (Iron, Carbon dioxide, Nitrogen etc.)

  - *{TXT:EDDI body mapped volcanism invariant amount}* - the invariant amount of volcanism ("Major", "Minor" or nothing)

  - *{TXT:EDDI body mapped volcanism invariant composition}* - the invariant composition of the volcanism (Iron, Carbon dioxide, Nitrogen etc.)

  - *{TXT:EDDI body mapped volcanism invariant type}* - the invariant type of volcanism: either "Geysers" or "Magma"

  - *{TXT:EDDI body mapped volcanism type}* - the localized type of volcanism: either "Geysers" or "Magma"


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

