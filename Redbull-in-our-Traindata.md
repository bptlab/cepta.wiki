# Finding the events in Traindata

After consulting the included README.md we will notice that Redbull trains travel through Germany, Austria and Switzerland.

We would like to create a query like the following (pseudo) SQL:

```
SELECT euroRailRunId
FROM traininformationdata
JOIN redbull ON trainId
WHERE locationId = id("Buchs SG") OR locationId = id("Ludesch")
```

### finding the locations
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

We then grab their IDs.

### creating the mongo query

We can join collections with the $lookup`` operator. Unlike in SQL however, the result can contain documents that had no matches in the joined collection, so we need to `$match` those out.

The following query _should_ work, but is incredibly slow right now:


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
to save them to their own collection.

### creating a subset of traininformationdata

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


