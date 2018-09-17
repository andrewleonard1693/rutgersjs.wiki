# getRouteList
Used to retrieve a list of all routes associated with rutgers buses

```javascript
function getRouteList()
```
### Parameters
None
### Usage
```javascript
rutgersjs.getRouteList().then(function(list){
	console.log(list)
}).catch(err => console.log(err))
```
### Result
```javascript
[ { tag: [ 'kearney' ], title: [ 'Kearney/Harrison' ] },
  { tag: [ 'penn' ],
    title: [ 'Penn Station Local' ],
    shortTitle: [ 'Penn Sta Local' ] },
  { tag: [ 'pennexpr' ],
    title: [ 'Penn Station Express' ],
    shortTitle: [ 'Penn Sta Express' ] },
  { tag: [ 'mdntpenn' ],
    title: [ 'Midnight Express Penn Station' ],
    shortTitle: [ 'Midnight Express' ] },
  { tag: [ 'connect' ], title: [ 'Campus Connect' ] },
  { tag: [ 'a' ], title: [ 'A' ] },
  { tag: [ 'b' ], title: [ 'B' ] },
  { tag: [ 'c' ], title: [ 'C' ] },
  { tag: [ 'ee' ], title: [ 'EE' ] },
  { tag: [ 'f' ], title: [ 'F' ] },
  { tag: [ 'h' ], title: [ 'H' ] },
  { tag: [ 'lx' ], title: [ 'LX' ] },
  { tag: [ 'rexb' ], title: [ 'REX B' ] },
  { tag: [ 'rexl' ], title: [ 'REX L' ] },
  { tag: [ 's' ], title: [ 'All Campuses' ] },
  { tag: [ 'w1' ],
    title: [ 'New Brunsquick 1 Shuttle' ],
    shortTitle: [ 'NB 1 Shuttle' ] },
  { tag: [ 'w2' ],
    title: [ 'New Brunsquick 2 Shuttle' ],
    shortTitle: [ 'NB 2 Shuttle' ] },
  { tag: [ 'wknd1' ], title: [ 'Weekend 1' ] },
  { tag: [ 'wknd2' ], title: [ 'Weekend 2' ] },
  { tag: [ 'rbhs' ], title: [ 'RBHS/Hospital' ] },
  { tag: [ 'housing' ],
    title: [ 'Housing Shopping Shuttle' ],
    shortTitle: [ 'Housing Shopping' ] },
  { tag: [ 'ccexp' ], title: [ 'Campus Connect Express' ] } ]
```
# getStopsOnRoute
```javascript
function getStopsOnRoute(routeTitle)
```
Used to get all stops that are a on a specified bus route 
### Parameters
**Type:** String

**Description** Title of desired route to find stops along

### Usage

```javascript
rutgersjs.getStopsOnRoute('EE').then(function(stops){
	console.log(stops)
}).catch(err => console.log(err))
```

### Result

```javascript
{ routeTitle: 'EE',
  routeTag: 'ee',
  stops:
   [ { tag: 'scott',
       title: 'Scott Hall',
       lat: 40.4995732,
       lon: -74.4482433 },
     { tag: 'traine',
       title: 'Train Station',
       lat: 40.4981979,
       lon: -74.445116 },
     { tag: 'patersons',
       title: 'Paterson Street',
       lat: 40.495062,
       lon: -74.443997 },
     { tag: 'rockoff',
       title: 'Rockoff Hall',
       lat: 40.4918304,
       lon: -74.4430403 },
     { tag: 'pubsafs',
       title: 'Public Safety Building South',
       lat: 40.4870501,
       lon: -74.4398701 },
     { tag: 'redoak_a',
       title: 'Red Oak Lane',
       lat: 40.482988,
       lon: -74.437542 },
     { tag: 'lipman',
       title: 'Lipman Hall',
       lat: 40.48127,
       lon: -74.43629 },
     { tag: 'foodsci',
       title: 'Food Sciences Building',
       lat: 40.47891,
       lon: -74.43571 },
     { tag: 'biel',
       title: 'Biel Road',
       lat: 40.4799995,
       lon: -74.4325226 },
     { tag: 'henders',
       title: 'Henderson',
       lat: 40.4809499,
       lon: -74.4287199 },
     { tag: 'katzenbach',
       title: 'Katzenbach',
       lat: 40.48304,
       lon: -74.4315999 },
     { tag: 'gibbons',
       title: 'Gibbons',
       lat: 40.48523,
       lon: -74.43194 },
     { tag: 'college_a',
       title: 'College Hall',
       lat: 40.4855099,
       lon: -74.4371999 },
     { tag: 'pubsafn',
       title: 'Public Safety Building North',
       lat: 40.4876259,
       lon: -74.4402073 },
     { tag: 'liberty',
       title: 'Liberty Street',
       lat: 40.4932471,
       lon: -74.4433992 },
     { tag: 'patersonn',
       title: 'Paterson Street',
       lat: 40.495286,
       lon: -74.443878 },
     { tag: 'trainn_a',
       title: 'Train Station',
       lat: 40.4974894,
       lon: -74.4444598 },
     { tag: 'zimmerli',
       title: 'Zimmerli Arts Museum',
       lat: 40.4997074,
       lon: -74.4450693 },
     { tag: 'stuactcntr',
       title: 'Student Activities Center',
       lat: 40.5040199,
       lon: -74.4490599 },
     { tag: 'rutgerss_a',
       title: 'College Avenue Student Center',
       lat: 40.50342,
       lon: -74.45215 } ] }
```

# getStop
Used to get a stop by the specified title. This will return an object containing the specified stop's tag, title, latitude, and longitude
```javascript
function getStop(stopTitle)
```
### Parameters
**Type:** String

**Description** Title of the stop to retrieve
### Usage
```javascript
rutgersjs.getStop("Scott Hall").then(function(stop){
	console.log(stop)
}).catch(err =>console.log(err))
```