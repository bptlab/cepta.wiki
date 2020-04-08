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

This will list the trainsections of this trainrun. 

### Getting the LiveTrainEvents

We need the `id` from the sections.
We can then query for those to find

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