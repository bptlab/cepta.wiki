# Finding the events in Traindata

After consulting the included README.md we will notice that Redbull trains travel through Germany, Austria and Switzerland.

We would like to create a query like the following (pseudo) SQL:

```
SELECT euroRailRunId
FROM traininformationdata
JOIN redbull ON trainId
JOIN locations ON locationId
WHERE country = "GER", ="CH", = "AT"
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

### creating the mongo query

We can join collections with the $lookup`` operator. Unlike in SQL however, the result can contain documents that had no matches in the joined collection, so we need to `$match` those out.

The following query _should_ work, but is incredibly slow right now:


```
db.getCollection('livetraindata').aggregate([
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
       
    {$lookup : 
        {
        localField: "locationId",
        from: "dach_locations",
        foreignField: "id",
        as: "locationdata"
        }
    },
    {$match:
        {locationdata : 
            {$size: 1}
        }    
    },
    {$match :
        {$or : [
                {"locationdata.nameLong" : "Buchs SG"},
                {"locationdata.nameLong" : "Ludesch"}
        ]}  
    },
])
```

We somehow need to change the last part where we match stations.


