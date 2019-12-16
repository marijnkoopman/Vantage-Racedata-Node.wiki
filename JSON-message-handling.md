Onderste objecten fungeren als selectoren:

typeName: een naam  // bepaalt hoe bericht af te handelen -> via een switch een of meerdere functies aanroepen
competitionId: ID  // competitions: { competitionId , ... }
distanceId: ID // competitions: { competitionId { distanceId , ... } }
heat: {round: #1,number: #2}

Dus deze boomstructuur:
`competitionId`