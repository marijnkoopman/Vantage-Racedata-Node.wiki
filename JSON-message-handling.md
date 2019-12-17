Onderste objecten fungeren als selectoren volgens een min of meer vaste structuur:

`typeName: "event naam"`  bepaalt hoe bericht af te handelen -> via een switch een of meerdere functies aanroepen

`competitionId: ID`

`distanceId: ID`

`heat: {round: #,number: #}`

`race: ID`

Bovenste object is altijd data, maar soms eerdere ook, met name bij indexberichten. Het lijkt erop dat er een object moet komen dat de actieve heats, indices, startpulsen, etc bijhoudt. Plus een tweede groot object dat meer statische waarden opslaat. Die kan opgebouwd volgens onderstaande structuur. Vullen / updaten aan de hand van het van onder naar boven verwerken van de identifiers in het binnengekomen bericht:

```
{      _// Competition(De)ActivatedEvent vervangt alle objecten in dit object_
   "competitionId": _competitionID_,
   "competition": {
      "distances": [      _// Distance(De)ActivatedEvent voegt toe aan dan wel verwijdert een object in dit array_
         {
            "Id": _distanceId_,
            "competitionId": _competitionId_,
            _"etc. etc."_
            "heats": [     _// Heat(De)ActivatedEvent voegt toe aan dan wel verwijdert een object in dit array_
               {
                  "round": #,
                  "number: #,
                  "races": [
                     {
                        "race": {
                                 id: _raceId_,
                                 _etc. etc.,_
                        },
                     _etc. etc.,_
                     "start": #,
	             "passings": [],        _// RacePassingAddedEvent voegt een object toe aan dit array_
	             "laps": [],            _// RaceLapAddedEvent voegt een object "lap" toe aan dit array_
                                            _// LastPresentedRaceLapChangedEvent update een object "lap" in dit array_
                                            _// RaceLapUpdatedEvent update een object "lap" in dit array_
	             "estimatedLaps": []    _// RaceNextLapIndexChangedEvent verwijst naar een object uit dit array_
                                            _// LastPresentedRaceLapChangedEvent object "lap" verwijst naar index in dit array_
                  ],
                  [
                     _idem voor tweede race in deze heat_
                  ],
                  _// HeatNextLapIndexChangedEvent voegt indexwaarden toe aan dit object_
               },
               {
                  _idem voor andere actieve heat_
               }
            ]
         },
      ],
      "distanceCombinations": [],
      _"etc etc"_
   }
```