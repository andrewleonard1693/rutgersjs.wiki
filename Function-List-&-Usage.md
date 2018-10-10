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
# getAllStops
Used to get all stops along any and all routes
```javascript
function getAllStops()
```
### Parameters
None
### Usage
```javascript
rutgersjs.getAllStops().then(function(stops){
	console.log(stops)
}).catch(err =>console.log(err))
```
# getRoutePredictions
Used to get bus arrival predictions for all stops associated with a specific route
```javascript
function getRoutePredictions(routeTitle)
```
### Parameters
**Type:** String

**Description:** Route for which you want to find stop predictions for
### Usage 
```javascript
rutgersjs.getRoutePredictions("EE").then(function(predictions){
	console.log(predictions)
}).catch(err =>console.log(err))
```
# getStopPredictions
Used to get predictions for a single stop for all routes that are associated with that stop
```javascript
function getStopPredictions(stopTitle)
```
### Parameters
**Type:** String

**Description:** The title of the stop for which you would like to get predictions for

### Usage
```javascript
rutgersjs.getStopPredictions("Scott Hall").then(function(predictions){
	console.log(predictions)
}).catch(err =>console.log(err))
```
