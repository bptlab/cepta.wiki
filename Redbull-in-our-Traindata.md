# Finding the events in Traindata

After consulting the included README.md we will notice that Redbull trains travel through Germany, Austria and Switzerland.

## ... In TrainInformationData

TrainInformation-Events include live-events aswell as planned-events. So by finding the traininformation-events we should later be able to find those aswell. This is why we start with the TrainInformationData:

We would like to create a query like the following (pseudo) SQL:

```
SELECT euroRailRunId
FROM traininformationdata
JOIN redbull ON trainId
WHERE locationId = id("Buchs SG") OR locationId = id("Ludesch")
```

### Finding The LocationIds
We first create a new table which only includes the locations from the mentioned countries:
```

db.getCollection('locationdata').aggregate([
    {$match:
            {$or:[
                    {country: "DE"},
                    {country: "AT"},
                    {country: "CH"}
            ]}
    },
    {$out: "dach_locations"}
])
```
these are then saved to their own collection "dach_location".

Now we need to find the two stations, "Buchs SG" and "Ludesch".
I did that via a regex, as I could not find the "Buchs (SG)" in the database: 
```
db.getCollection('locationdata').find({nameLong : {$regex: "Buchs"}})
```

We then grab their IDs. Just hardcoding for two locations is much faster than making a join over them.

### Finding The EuroRailRunIds

We can join collections with the ``$lookup`` operator. Unlike in SQL however, the result can contain documents that had no matches in the joined collection, so we need to `$match` those out.

```
db.getCollection('traininformationdata').aggregate([
      {$lookup : 
            {
            localField: "trainNumberReference",
            from: "redbull",
            foreignField: "trainId",
            as: "redbull"
            }
       },
       
       {$match:
            {redbull : 
                {$not: {$size: 0}}
            }    
        },
        {$match:
            {$or: [
                {startLocationid: 58},
                {endLocationid: 58},
                {startLocationid: 4006470},
                {endLocationid: 4006470},
            ]} 
        },
   { $project: {"euroRailRunId" : 1} },
])
```

This will give us all the euroRailRunIds of the Redbull trains. We can then use 
```
{$out: "redbull_euroRailRunIds"}
```
in the aggregation pipeline to save them to their own collection.

We can then also group up the euroRailRunIds with the sections:
```
db.getCollection('redbull_traininformationdata').aggregate([
{$group: 
            {
                _id: "$euroRailRunId",
                sectionIds: {$addToSet: "$id"}
            }
        },
{$out: "redbull_euroRailRunIds_with_sectionIds"}

])
```

### Creating A Subset Of TrainInformationData

We can now use these euroRailRunIds to create a managable collection that includes all events for the redbull traindata. 

```
db.getCollection('traininformationdata').aggregate([
      {$lookup : 
            {
            localField: "euroRailRunId",
            from: "redbull_euroRailRunIds",
            foreignField: "euroRailRunId",
            as: "errid"
            }
       },
       
       {$match:
            {errid : 
                {$not: {$size: 0}}
            }    
        },
       {$project: {"errid" : 0}},
       {$out: "redbull_traininformationdata"}

])
```

the `$project` operator is used to omit the joined field.

## Recreating A Whole TrainRun

We now have the sectionIds to one trainRun in `redbull_euroRailRunIds_with_sectionIds`.
We can choose one trainRun and grab the included sectionIds and query for alle LiveEvents or PlanEvents:

### Getting The TrainSections

First, we query for all Trainsections of one euroRailRun (e.g. 37617345):

```
db.getCollection('redbull_euroRailRunIds_with_sectionIds').find({_id:37617345})
```

This will list the trainsections of this trainrun (e.g. in this case 45592605 and 45575770)

### Getting the LiveTrainEvents

We can then query for those:

... the events in LiveTrainData:
```
db.getCollection('livetraindata').aggregate([
    {$match:
        {$or:[
                {trainSectionId: 45592605},
                {trainSectionId: 45575770},
        ]}
    },
    {$sort: {eventTime:1}},
    {$project: {ruId:0 ,followingImId:0, imId:0, id:0, _id:0}},
    {$lookup : 
        {
		localField: "stationId",
        from: "locationdata",
        foreignField: "id",
        as: "stationInfo"
        }
    },
    {$addFields: 
        {
            "locationName": "$stationInfo.nameLong",
            "locationCountry": "$stationInfo.country"
        }
    }
])
```
...or in PlannedTrainData:
```

db.getCollection('plannedtraindata').aggregate([
    {$match:
        {$or:[
                {trainSectionId: 45592605},
                {trainSectionId: 45575770},
        ]}
    },
    {$sort: {plannedEventTime:1}},
    {$project: {ruId:0 ,followingImId:0, imId:0, id:0, _id:0}},
    {$lookup : 
        {
		localField: "stationId",
        from: "locationdata",
        foreignField: "id",
        as: "stationInfo"
        }
    },
    {$addFields: 
        {
            "locationName": "$stationInfo.nameLong",
            "locationCountry": "$stationInfo.country"
        }
    }
])
```


# Finding information in the PME and VSP dataset

## Analysing one specific Red-Bull train in the PME - Dataset

**prodDate und trainId beschreiben einen Zugverlauf!**

#### Find the Full Name of a station

db.getCollection('locationdata').find({"stationAbbreviation": "BU"})

#### Find the abbreviation (rl100) of a station
`
db.getCollection('locationdata').find({"stationName": "Buchs SG"})

#### Search for the start of a specific train
The example is for the train with the trainId 49054 on January third.
Modify the query when you want to find other trainIds or a different day. You can display startStation, endStation or anything in between

**Result:**
- We found out that 49054 leaves the factory at "Buchs SG" on January third at 6:19:54 with a delay of -118 (too early)

```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054}//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060},
            {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $or : [
             {"rl100": "BU"}, //{"rl100": "Lt"},
        ]
    },
    {
        $or : [
            {"firstStation": true}, {"lastStation": true}
        ]
    },
    {
        $or : [
            {"prodDate": {"$lte": ISODate("2019-01-04 00:00:00.000Z")}}
        ]
    }
    ]
 }
)
```

#### Investigate rail run
For many cases a further investigation than the one stated below is not necessary. Is the train with the last station at the proper finish of the transport than you are done but if not? Is there maybe a following rail run associated to the same train?

The example below is for the train with the trainId 49054 on January third.
Modify this query when you want to find other trainIds or on a different day.

**Result:**
- 49054 passes in total 15 stations and arrives in Pratteln (PR) on January third at 9:17:52 with a delay of -138 (too early)

```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054}//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060},
            //{"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-01-03 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-01-03 00:00:00.000Z")}}
        ]
    }
    ]
 }
).sort( { departureTime: 1 } )
```

##### Further rail run
For the trainId 49054 on January third is a further investigation necessary because we are not in the destination we want to be.
Since we reached a endStation with the other trainId, we are looking for another trainId (that is starting) close to Pratteln ( lat, long of station info give insights).

**Result:**
- 49063 starts in Basel (next big city to Pratteln) on January third at 9:35:38 or 49051 with prodDate 2019-01-03 starts 9 hours later
- other stations are too far away or the train continues very late

```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060},
            {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $or : [
            {"firstStation": true}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-01-03 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-01-03 00:00:00.000Z")}}
        ]
    },
    {
        $and : [
            {"departureTime": {"$gte": ISODate("2019-01-03 08:00:00.000Z")}}
        ]
    },
    {
        $or : [
           // {"rl100": "PR"}
            {"stationCountryCode": 80},{"stationCountryCode": 85}
        ]
    }   
    ]
 }
).sort( { departureTime: 1 } )
```

##### Investigation of the trainId 49063 on January third
We want to see where the train is going...

**Result:**
- 49063 drives till Pfäffikon and arrives on January first at 13:54:44 afterwards the train leaves the next day as a S (Special) train
  - different possible reasons for the continue as a special train discussed below with Synfioo and DB Cargo
- There is the same TrainId noted with a different firstStation, the train comes from Germany to Switzerland -> possibly a data problem

```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49063}//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060},
            //{"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-01-03 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-01-03 00:00:00.000Z")}}
        ]
    }
    ]
 }
).sort( {departureTime: 1}, { arrivalTime: 1 })
```

#### Other good rail run
TrainID 49054 on January 9th from "Buchs SG" till Duisburg

**Result:**
- the train passes 217 stations, crosses one border and has a delay of -28
- German trains are special trains until Köln-Gremburg.

```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054}//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060},
            //{"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-01-09 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-01-09 00:00:00.000Z")}}
        ]
    }
    ]
 }
).sort( { tripId: 1 } )
```  

**Info:**
- on the 30.01, 15.01, 24.01 the trainId 49054 has a high delay value
- on the 30.01 2 major delays happened in one station - What happened? Could not continue the drive right away?

### Comparison to VSP

#### Save query result in a different collection

```
db.pmeExample.save(db.checkpoints.find(
 {
    $and: [
    {
        $or : [
            {"trainId":49063}//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060},
            //{"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-01-30 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-01-30 00:00:00.000Z")}}
        ]
    }
    ]
 }
).sort( {tripId: 1}).toArray());
```

#### Preliminary considerations
- 2993 results for all events in VSP corresponding Switzerland
- XS is the prefix for all stations in Switzerland (BU --> XSBU)

```
db.getCollection('vsp').find(
{
    $and: [
        {"stationId": {$regex: "XS[a-zA-Z]*"}},
        {"countryCode": 85},
    ]

}).count()
```

#### Find trains associated to RB in VSP

```
db.getCollection('vsp').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054}, //{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060}, {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $or : [
            {'stationId': 'XSBU'}
        ]
    },
    ]
 }
).sort({actualTime: 1})
```

**Dates in the VSP dataset associated to trainId: 49054**
02-05, 02-06, 02-08, 02-12, 04-17, 05-28, 05-31, 06-11, 06-21, 07-01, 08-12, 08-20, 08-21, 09-02, 09-05, 09-06, 09-09, 09-13, 09-25, 10-07


#### Query for PME
We are comparing the trainId 49054 on February 6th

**Result:**
- The final delay is 131 in Station KKBT (KKE K - 129)

```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054},//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060}, {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-02-06 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-02-06 00:00:00.000Z")}}
        ]
    }
    ]
 }
).sort({tripId: 1})
```

#### Query for VSP
We are comparing the trainId 49054 on February 6th

**Result:**
- The final delay is 6 in Station KKE K

```
db.getCollection('vsp').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054}, //{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060}, {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"productionDate": {"$gte": ISODate("2019-02-05 23:00:00.000Z")}}, {"productionDate": {"$lte": ISODate("2019-02-05 23:00:00.000Z")}}
        ]
    },
    {
        $and : [
            {"creationTimestamp": {"$gte": ISODate("2019-01-01 23:00:00.000Z")}}, {"creationTimestamp": {"$lte": ISODate("2019-04-05 23:00:00.000Z")}}
        ]
    }
    ]
 }
).sort({actualTime: 1})
```

**Learnings:**

- VSP has about a third of the events of PME
- VSP is one hour behind PME (probably different timezone and not calculated offset) - FIXED
- Both datasets provide the correct time of event (or they are at least equally wrong) - PME the time of the event is either in ArrivalTime or in DepartureTime for VSP it is actualTime
- *Both differ strongly in the minutes of delay*

##### Good Comparison
In the following example the trains have in almost every station the same delay but differ strongly in the number of stations that are registered.

```
db.getCollection('vsp').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054}, //{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060}, {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"productionDate": {"$gte": ISODate("2019-05-27 22:00:00.000Z")}}, {"productionDate": {"$lte": ISODate("2019-05-27 22:00:00.000Z")}}
        ]
    },
    {
        $and : [
            {"creationTimestamp": {"$gte": ISODate("2019-01-01 23:00:00.000Z")}}, {"creationTimestamp": {"$lte": ISODate("2019-06-05 23:00:00.000Z")}}
        ]
    }
    ]
 }
).sort({actualTime: 1})
```
```
db.getCollection('checkpoints').find(
 {
    $and: [
    {
        $or : [
            {"trainId":49054},//{"trainId":49050}, {"trainId":49051}, {"trainId":49052}, {"trainId":49053}, {"trainId":49054}, {"trainId":49055}, {"trainId":49056}, {"trainId":49057}, {"trainId":49058}, {"trainId":49059}, {"trainId":49060}, {"trainId":49061}, {"trainId":49062}, {"trainId":49063}, {"trainId":49064}, {"trainId":49066}, {"trainId":60055}, {"trainId":60065}, {"trainId":60067}, {"trainId":60076}, {"trainId":60486}, {"trainId":60487}, {"trainId":60489}
        ]
    },
    {
        $and : [
            {"prodDate": {"$gte": ISODate("2019-05-28 00:00:00.000Z")}}, {"prodDate": {"$lte": ISODate("2019-05-28 00:00:00.000Z")}}
        ]
    }
    ]
 }
).sort({tripId: 1})
```

#### Allgemeine Fragen (an Synfioo)

* Wofür steht das Prefix XS in dem rl100 Kürzel (statt BU ist es XSBU)? Diesen Fall haben wir in beiden Datensätzen gefunden und diese sind nicht unter locations verzeichnet. Es scheint als seien das Unterbahnhöfe oder ein Landkürzel für die Schweiz? Die 2. Theorie haben wir dahingehend getestet und in VSP sind alle Stationen der Schweiz mit diesem Kürzel versehen, jedoch taucht es nur selten bei PME auf.
  * Das X steht auf jeden Fall für Ausland (Nicht-Deutschland). Ob das S für Schweiz steht, wissen wir nicht.
* Wie kann es sein, dass ein Zug mehrere Stationen bewegt wird. Dies ist uns bei dem PME Datensatz begegnet. Ein Zugverlauf war in einem Ort zu Ende und in dieser Station ging für die nächsten 2 Monate kein Zug der den Red Bull Zügen zugeordnet werden konnte, sondern 20 Minuten später fuhr in der größeren, benachbarten Stadt ein Güterzug los (firstStation der tripId), der höchstwahrscheinlich zu dem vorigen zugeordnet werden kann. Wurden die Güter irgendwie von einem Ort zum nächsten bewegt oder denken wir hier ganz falsch? Wie erkennt ihr diese Zusammenhänge oder sind die Daten einfach unvollständig? Solltet ihr nicht genau wissen wovon ich rede, kann ich euch auch gerne die genauen Daten und Informationen, die wir diesbezüglich gefunden haben, zuschicken.
  * Die PME Daten sind nur auf Zugebene und da es sich bei Red Bull um einen Ganzzugverkehr handelt, sollten die PME Daten ausreichend sein. Wenn es aber in Einzelfällen doch Rangier- und Betriebsfahrten gibt mit eiznzelnen Wagen, so tauchen diese nicht in PME auf. Vielleicht sind in dem Fall aber auch die Daten unvollständig, wir können leider nur mutmaßen. Schicke uns gern die Infos, die du hast (insbesondere Zugnummer, Produktionsdatum, den/die betreffenden Ort/e) und wir können das nochmal abgleichen über unseren Zugang auf Bahn-Daten.
  * Haben hier zur Analyse den ISR Datensatz zur Verfügung gestellt bekommen
* Welche Situation tritt ein, wenn ein Zug an einem Tag keine lastStation (PIZ_LETZTE_MLD_FLG) verzeichnet hat und am nächsten Tag die Laufnummer des Zuges weiterläuft, aber diesmal agiert er als Sonderzug? Der Zug hat außerdem um 13 Uhr aufgehört zu fahren und erst am nächsten Tag die Fahrt um 14 Uhr aufgenommen. Ist ein möglicher Grund, das Güter wegen technischen Problemen auf eine andere Bahn wechseln mussten?
  * Hat sich das Produktionsdatum geändert oder ist es gleich geblieben? Es kann durchaus sein, dass der Zug einen ganzen Tag stand. Warum er dann als Sonderzug agiert, wissen wir nicht, das können wir Hannah fragen.
  * DB CARGO Antwort:
    * Weiterfahrt nicht möglich, wird abgestellt
    * Warum? Triebfahrzeugführer Schichtende am häufigsten
    * Wenn er über 20-24 Stunden steht muss er eine neue Nr bekommen
      * Bei uns hatte er die gleiche Nummer aber Sonderzug hat eig immer eine neue Nummer
      * Da muss neue Trasse bestellt werden die als neue ZugNr weitergeführt wird
      * Alternativ: Strecke gesperrt und Zug konnte nicht weiter wegen Baum oder Baustelle, neue Strecke wird dann gebucht
* Sollte die Zugnummer und das Produktionsdatum nicht eindeutig sein? Wir haben eine Situation im PME Datensatz gefunden bei der dies nicht der Fall ist und es 2 parallele Laufnummern gab. Es kann auch nicht an einem Fehler in der Laufnummer liegen, da beide Züge sehr entfernten Stationen passieren. Wir haben überlegt, ob eventuell trip_start_country (START_BVW) zusätzlich in die Betrachtung mit aufgenommen werden müsste. Es war jedoch bei deinem 80 und kann somit nicht der Fall sein.
  * Die Eindeutigkeit durch Zugnummer/Produktionsdatum innerhalb Deutschlands gibt es erst seit nicht allzu langer Zeit. Wir können Hannah fragen, seit wann genau. Wenn möglich, nutzt die Start-Station als zusätzliches Attribut, damit es eindeutig ist.
  * sollte eigentlich seit 2019 eindeutig sein und kann als Datenfehler eingestuft werden
* Wir haben außerdem über die Analyse mehrerer Zugläufe herausgefunden, dass PME und VSP gleiche Zeiten bei den Events besitzen, aber die Delays sehr unterschiedlich sind. Welchem Delay Wert kann man hier am Ehesten vertrauen? Sollten wir die Plandaten von dem ELETA Projekt zu diesem Zuglauf suchen und können diesem Wert vertrauen schenken?
  * Wir können Hannah fragen, ob PME oder VSP besser ist. Das System von ELETA bekommt die Daten auch von der Bahn ...
  * DB Cargo:
    * Regionales und Zentrales System gibt es
      * Deutschland wie Puzzle
      * Zugsteuerungssysteme arbeiten regional
      * Datenquelle holt die Infos aus den Systemen und macht die Verstpätungen
      * Nationales System guckt bei den Regionalen und macht Datenbereinigung
    * PME nicht aus der Train Run, sondern die die Nachts kommen haben Nachkorrekturen -> Da wird im Nachhinein korrigiert
      * DIe Plandaten sind immer der Fahrplan
    * Entweder man kriegt Summe aller regionalen Systemen oder die Aggregation mit Korrekturen
      * Das hat die DB “einfach so hingenommen”
    * Aus welche sollte man sich dann eher verlassen?
      * PME Daten haben viel mehr Stationen als VSP, keine Gründe aber ist er vertrauenswürdiger als VSP?
        * VSP läuft noch durch fachliche Schleife bei Track & Trace
        * VSP wird zur Qualitätsbewertung genutzt
        * Sollte akkurater sein

* In PME finden wir nur Züge die mit der Station “Buchs SG" und nicht “Ludesch” agieren. Kann es sein, dass die Züge die in Ludesch ein- und ausfahren nicht in der von euch zur Verfügung gestellten Liste zu finden sind?
  * Da es kaum Züge für Ludesch gibt, kann es sein, dass die gar nicht erst vorhanden sind in PME. Lasst dann Ludesch weg.

* Wofür steht in dem VSP Datensatz ProdAbfahrtszeit? - Am Anfang dachten wir es wäre die live DepartureTime des Zuges in dieser Station, jedoch kann dies nicht sein, wenn man die Daten mit PME vergleicht. Zum Vergleich mit PME funktioniert nur die IstZeit.
  * geplante Startzeit des Zuges
* Welches Datum kann der Spalte ProdAbfahrtszeit zugeordnet werden (Es ist nur eine Uhrzeit mit Offset angegeben)?
  * Produktionsdatum
* Wieso ist dieser Offset unterschiedlich zum ProdDatum? Diesbezüglich hatten wir ein Beispiel gefunden bei dem in ProdDate bereits aufgrund der Sommerzeit 2 Stunden Offset war und in ProdAbfahrtszeit nur 1 Stunde. Werden die Daten zu unterschiedlichen Zeitpunkten generiert, dass es dazu kommt? (Siehe Anhang)
  * Im angehängten Beispiel sehen wir überall Offset +1 Stunde. Weist uns gern auf die Spalten hin, die wir übersehen haben, oder schickt uns gern das richtige Beispiel.
* Wir haben festgestellt das die IstZeit in VSP ebenso ein Offset hat, den wir ignorieren wollen um die gleiche Zeit, konsistent mit den Events in PME, zu haben. Ratet ihr uns davon aus einem bestimmten Grund ab oder können wir das gerne so machen?
  * Wir nehmen an, dass  es sich bei beiden um die lokale deutsche Zeit handelt und das Offset deswegen weggelassen werden kann.

* In einem Land gibt es manchmal mehrere IMs und deswegen können wir nicht von einem Country_Code ("DE") auf die Id schließen wenn wr uns die IMID anschauen sondern brauchen ein seperates Mapping
  * seperates Mapping findet sich seperat in unserer MongoDB

