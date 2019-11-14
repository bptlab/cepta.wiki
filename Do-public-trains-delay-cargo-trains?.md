# Yes, but not relevant for our project because not much data and difficult to correlate

## What have I done?
I was looking fo any information about public transportations and there delays. I moved my way through the links that are listed below. Patrick Brosi in cooperation with Geops (Travic) have visualized all the data form GTFS Feeds where available. 

## What have I learned
- GTFS Feeds and GTFS Realtime-Feeds in particular is the data format we would like to have

## What problems occured?
- there is only a few countries with realtime-data for there train delays (this includes Netherlands and Switzerland), in most other countries only static train data is available

## Possible Proccedings
- use the realtime-data that is available and correlate it with possible cargo train data, develop the system extensible, that other countries can be added as soon as they are available (Problems: no information about the track the train is on)
- don't proceed this idea any longer (correlation is too difficult and no certain information can be generated)

## Useful Links
- https://www.zugverfolgung.com/db-deutsche-bahn
- -> zugverfolgung.com is using this software as a reference: https://tracker.geops.ch/
- -> they get there data from this list of GTFS Feeds https://tracker.geops.ch/feeds/
- -> More Feeds (mostly the same can be found here): https://openmobilitydata.org/feeds
- -> GTFS Feed specification and training can be found here: https://gtfs.org/getting-started/
- -> Fahrplan-API of the Deutsche Bahn can be found here: https://data.deutschebahn.com/dataset/api-fahrplan/resource/fb76266a-cb36-4604-b9eb-61e982a62a29

## Emails that are waiting for a reply
- deutschebahn.com: "Fahrplan API" or Realtime-Data in generell
- zugverfolgung.com: Train delays for some long-distance trips