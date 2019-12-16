Onderste objecten fungeren als selectoren:

typeName: een naam  // bepaalt hoe bericht af te handelen -> via een switch een of meerdere functies aanroepen
competitionId: ID
distanceId: ID
heat: {round: #,number: #}


Dus onderstaande boomstructuur hanteren en vullen /updaten aan de hand van het van onder naar boven verwerken van de identifiers in het binnengekomen bericht:

- - competitionId
- - - distanceId
- - - - round
- - - - - number
- - - - - - raceId