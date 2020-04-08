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

### ... in LiveTrainData and PlannedTrainData

We collect all locations by using `db.redbull_traininformation.distinct("startLocationId")` and `db.redbull_traininformation.distinct("endLocationId")`.

Now we can match the events against the redbull trainIds and the locations to get the relevant events:

```
db.getCollection('plannedtraindata').aggregate([
{$match: 
    {$or: [
        {trainId : 49050},
        {trainId : 49051},
        {trainId : 49052},
        {trainId : 49053},
        {trainId : 49054},
        {trainId : 49054},
        {trainId : 49055},
        {trainId : 49056},
        {trainId : 49056},
        {trainId : 49057},
        {trainId : 49058},
        {trainId : 49059},
        {trainId : 49060},
        {trainId : 49061},
        {trainId : 49062},
        {trainId : 49063},
        {trainId : 49064},
        {trainId : 49066},
        {trainId : 60055},
        {trainId : 60065},
        {trainId : 60067},
        {trainId : 60076},
        {trainId : 60486},
        {trainId : 60487},
        {trainId : 60489}      
    ]}    
},

{$match: 
    {$or: [
        {stationId: 40},
        {stationId: 800055},
        {stationId: 800061},
        {stationId: 4000248},
        {stationId: 4000322},
        {stationId: 4000378},
        {stationId: 4000426},
        {stationId: 4000428},
        {stationId: 4000518},
        {stationId: 4000564},
        {stationId: 4001140},
        {stationId: 4001770},
        {stationId: 4001854},
        {stationId: 4003188},
        {stationId: 4003298},
        {stationId: 4003340},
        {stationId: 4003384},
        {stationId: 4003394},
        {stationId: 4004356},
        {stationId: 4004966},
        {stationId: 4004986},
        {stationId: 4005028},
        {stationId: 4005072},
        {stationId: 4018862},
        {stationId: 4019382},
        {stationId: 4022032},
        {stationId: 4023336},
        {stationId: 4024142},
        {stationId: 4040214},
        {stationId: 4040820},
        {stationId: 4093943},
        {stationId: 4193389},
        {stationId: 4193392},
        {stationId: 4193393},
        {stationId: 4193427},
        {stationId: 4193475},
        {stationId: 4193482},
        {stationId: 4193505},
        {stationId: 4199849},
        {stationId: 58},
        {stationId: 800041},
        {stationId: 4000426},
        {stationId: 4000428},
        {stationId: 4000562},
        {stationId: 4003232},
        {stationId: 4005028},
        {stationId: 4005072},
        {stationId: 4005760},
        {stationId: 4022026},
        {stationId: 4025742},
        {stationId: 4193427}
        
    ]}    
},
{$out: "redbull_plannedtraindata"}
])
```
