Welcome to the nearest-restuarent wiki!
# Details
## Backend:
**Language** : Node - v8.9.4

**Package Manager **: NPM - v6.8.0

**Framework** : LoopBack - v3.x

**Database** : MongoDB

**Environment Variable Management** : dotenv

Local Setup Clone the git repository Install project dependencies npm install Copy the ecosystm.env from conf directory to the user's home directory e.g. /Users/mark/ To start the server node .

I have already converted the KML file into GeoJSON and stored a JSON file. It will insert to db when you tried to start the project.

## Database

Please create a mongoDB with name and update the same with ENV file. after starting the project please createIndex to the collection(Outlet)

 `db.Outlet.createIndex( { geometry : "2dsphere" } )`
`{`
    `"createdCollectionAutomatically" : false,`
    `"numIndexesBefore" : 1,`
    `"numIndexesAfter" : 2,`
    `"ok" : 1`
`}`
## Frontend
React - 16.X