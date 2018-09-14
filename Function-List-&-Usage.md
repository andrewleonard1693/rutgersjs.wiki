# getRouteList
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
### Parameters
**Type:** String

**Description** Title of desired route to find stops along

### Usage