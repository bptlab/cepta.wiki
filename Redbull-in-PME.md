prodDate und trainId beschreiben einen Zugverlauf.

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
            {"rl100": "Lt"}, {"rl100": "BU"}
        ]
    }, 
    {
        $or : [
            {"firstStation": true}, {"lastStation": true}
        ]
    }
    ]
 }
)
```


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
            {"rl100": "Lt"}, {"rl100": "BU"}
        ]
    }
    ]
 }
)
```