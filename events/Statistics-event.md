Statistics provided at the beginning of a game session.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `bankaccount.wealth` The commander's current total wealth in credits (including all assets)

  * `bankaccount.spentonships` The credits spent on ships

  * `bankaccount.spentonoutfitting` The credits spent on outfitting

  * `bankaccount.spentonrepairs` The credits spent on repairs

  * `bankaccount.spentonfuel` The credits spent on fuel

  * `bankaccount.spentonammoconsumables` The credits spent on ammo and consumables

  * `bankaccount.spentoninsurance` The credits spent on insurance

  * `bankaccount.insuranceclaims` The number of insurance claims filed

  * `bankaccount.ownedshipcount` The number of ships owned

  * `combat.bountiesclaimed` The number of bounties claimed

  * `combat.bountyhuntingprofit` The total credits earned from bounty claims

  * `combat.combatbonds` The number of combat bonds claimed

  * `combat.combatbondprofits` The total credits earned from combat bond claims

  * `combat.assassinations` The number of assassinations performed

  * `combat.assassinationprofits` The total credits earned from assassinations

  * `combat.highestsinglereward` The largest credit reward collected from combat

  * `combat.skimmerskilled` The number of skimmers destroyed

  * `crafting.countofusedengineers` The total number of engineers used

  * `crafting.recipesgenerated` The total number of recipes generated

  * `crafting.recipesgeneratedrank1` The total number of grade 1 recipes generated

  * `crafting.recipesgeneratedrank2` The total number of grade 2 recipes generated

  * `crafting.recipesgeneratedrank3` The total number of grade 3 recipes generated

  * `crafting.recipesgeneratedrank4` The total number of grade 4 recipes generated

  * `crafting.recipesgeneratedrank5` The total number of grade 5 recipes generated

  * `crime.notoriety` The current criminal notoriety

  * `crime.fines` The number of fines received

  * `crime.totalfines` The total credits accumulated in fines

  * `crime.bountiesreceived` The number of bounties received

  * `crime.totalbounties` The total credits accumulated in bounties

  * `crime.highestbounty` The largest credit bounty received

  * `exploration.systemsvisited` The number of systems visited

  * `exploration.profits` The total number of credits earned from exploration

  * `exploration.planetsscannedlevel2` The number of planets and moons scanned to level 2

  * `exploration.planetsscannedlevel3` The number of planets and moons scanned to level 3

  * `exploration.highestpayout` The largest credit reward from exploration

  * `exploration.totalhyperspacedistance` The total distance traveled in light years

  * `exploration.totalhyperspacejumps` The total number of hyperspace jumps performed

  * `exploration.greatestdistancefromstart` The largest distance traveled in light years from starting

  * `exploration.timeplayedseconds` The total time played, in seconds

  * `materialtrader.tradescompleted` The number of trades performed at a material trader

  * `materialtrader.materialstraded` The number of materials traded at a material trader

  * `materialtrader.encodedmaterialstraded` The number of encoded materials traded at a material trader

  * `materialtrader.rawmaterialstraded` The number of raw materials traded at a material trader

  * `materialtrader.grade1materialstraded` The number of grade 1 materials traded at a material trader

  * `materialtrader.grade2materialstraded` The number of grade 2 materials traded at a material trader

  * `materialtrader.grade3materialstraded` The number of grade 3 materials traded at a material trader

  * `materialtrader.grade4materialstraded` The number of grade 4 materials traded at a material trader

  * `materialtrader.grade5materialstraded` The number of grade 5 materials traded at a material trader

  * `mining.profits` The total number of credits earned from mining

  * `mining.quantitymined` The number of commodities refined from mining

  * `mining.materialscollected` The number of materials collected while mining

  * `multicrew.timetotalseconds` The total time spent in multicrew, in seconds

  * `multicrew.gunnertimetotalseconds` The total time spent in multicrew in a gunner role, in seconds

  * `multicrew.fightertimetotalseconds` The total time spent in multicrew in a fighter role, in seconds

  * `multicrew.multicrewcreditstotal` The total credits rewarded in multicrew

  * `multicrew.multicrewfinestotal` The total credits accumulated in fines received in multicrew

  * `npccrew.totalwages` The total credits paid to npc crew

  * `npccrew.hired` The number of npc crew hired

  * `npccrew.fired` The number of npc crew fired

  * `npccrew.died` The number of npc crew which have died

  * `passengers.accepted` The total number of passengers accepted for transport

  * `passengers.disgruntled` The total number of disgruntled passengers

  * `passengers.vip` The total number of VIP passengers transported

  * `passengers.delivered` The total number of passengers delivered

  * `passengers.ejected` The total number of passengers ejected

  * `searchandrescue.traded` The total number of search and rescue items traded

  * `searchandrescue.profit` The total number of credits earned from search and rescue

  * `searchandrescue.count` The number of search and rescue transactions

  * `smuggling.blackmarketstradedwith` The number of black markets traded with

  * `smuggling.blackmarketprofits` The total credits earned from trading with black markets

  * `smuggling.resourcessmuggled` The number of resources smuggled

  * `smuggling.averageprofit` The average credits earned from black market transactions

  * `smuggling.highestsingletransaction` The largest credit reward from smuggling

  * `thargoidencounters.wakesscanned` The number of Thargoid wakes scanned

  * `thargoidencounters.imprints` The number of Thargoid imprints achieved

  * `thargoidencounters.totalencounters` The total number of Thargoid enounters

  * `thargoidencounters.lastsystem` The last system where a Thargoid was enountered

  * `thargoidencounters.lastshipmodel` The last ship piloted during a Thargoid enounter

  * `trading.marketstradedwith` The number of legal markets traded with

  * `trading.marketprofits` The total credits earned from trading with legal markets

  * `trading.resourcestraded` The number of resources traded

  * `trading.averageprofit` The average credits earned from legal market transactions

  * `trading.highestsingletransaction` The largest credit reward from trading

  * `cqc.creditsearned` The total credits earned from CQC combat

  * `cqc.timeplayedseconds` The total time spent in CQC combat, in seconds

  * `cqc.killdeathratio` The ratio of kills to deaths in CQC combat

  * `cqc.kills` The total number of kills earned in CQC combat

  * `cqc.winlossratio` The ratio of wins to losses in CQC combat

To respond to this event in VoiceAttack, create a command entitled ((EDDI statistics)). The event information can be accessed using the following VoiceAttack variables




For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

