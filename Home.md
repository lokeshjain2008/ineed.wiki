##Welcome to the ineed wiki!

### Introduction



### How to Setup 


### Technologies used

- [Meteor](https://www.meteor.com/) 
- React
- mongoDb [link](https://docs.mongodb.com/manual/tutorial)


### How to Use

### Mongo Geo-spatial search

Sample Json for grocery stores:

{"location":{"coordinates":[12.908769, 77.603566],"type":"Point"},"name":"Krishna Stores"} {"location":{"coordinates":[12.906872, 77.599813],"type":"Point"},"name":"Godrej Nature Basket"} {"location":{"coordinates":[12.927128, 77.594633],"type":"Point"},"name":"Balaji Stores"}

import the json into mongo collection:

mongoimport --db ineed --collection grocerystores < ~/Documents/grocery_stores.json 

create geospatial index;

db.grocerystores.createIndex({ location: "2dsphere" })

Now can query using below;

User Location: 12.908946, 77.605118 ( Pristine Residency )

Within:
1 Km 
db.grocerystores.find({ location: { $geoWithin: { $centerSphere: [ [ 12.908946, 77.605118 ], 1 / 6371 ] } } })

near-sphere;
1Km
db.grocerystores.find({ location: { $nearSphere: { $geometry: { type: "Point", coordinates: [ 12.908769, 77.603566 ] }, $maxDistance: 1 * 1000 } } })











