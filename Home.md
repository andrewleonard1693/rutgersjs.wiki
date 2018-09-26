# Introduction
rutgersjs is a Rutgers API wrapper based in node.js. In its current form, rutgersjs supports retrieving common
information about bus routes, stops, predictions and locations. Further releases will include methods
to interact with other services of the Rutgers API such as Schedule of Classes and Events.

The goal of rutgersjs is to provide a flexible, comprehensive interface to the various Rutgers API services.

Credit to [nextbusjs](https://github.com/rf/nextbusjs) and its developer [Russ Frank](https://github.com/rf/nextbusjs) for helping influence the creation of this project.

# Features
rutgersjs is mostly asynchronous in its operation, making requests to the nextbus api endpoints for rutgers. Because of this, all functions included in rutgersjs return javascript promises. This makes it easier and cleaner to manage the asynchronous operations.

## A Few Examples

Aside from predicting bus arrival times at stops, some other information could prove useful for developers.

```javascript
function getStopsOnRoute(routeTitle)
```
Returns a promise holding an object containing the route title, route tag, and an array of objects representing its associated stops

Here's how to use it

```javascript
const rutgersjs = require('rutgersjs')

rutgersjs.getStopsOnRoute("EE").then(function(stops){
	console.log(stops)
})
```
and here's its result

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
Or maybe you want to get predictions for all routes to one specific stop
```javascript
function getStopPredictions(stopTitle)
```
Again, this returns a promise and here's an example of how to use it
```javascript
const rutgersjs = require('rutgersjs')

rutgersjs.getStopPredictions('Scott Hall').then(function(predictions){
	console.log(predictions);
}).catch(err => console.log(err));
```
..and its result looks like this
```javascript
[ { routeTitle: 'A',
    routeTag: 'a',
    prediction:
     { title: 'Scott Hall',
       direction: 'To Busch Student Center',
       predictionAvailable: true,
       predictions: [Array] } },
  { routeTitle: 'EE',
    routeTag: 'ee',
    prediction:
     { title: 'Scott Hall',
       direction: 'To Henderson Apartments',
       predictionAvailable: true,
       predictions: [Array] } },
  { routeTitle: 'F',
    routeTag: 'f',
    prediction:
     { title: 'Scott Hall',
       direction: 'To Henderson Apartments',
       predictionAvailable: true,
       predictions: [Array] } },
  { routeTitle: 'H',
    routeTag: 'h',
    prediction:
     { title: 'Scott Hall',
       direction: 'To Busch Student Center',
       predictionAvailable: true,
       predictions: [Array] } },
  { routeTitle: 'LX',
    routeTag: 'lx',
    prediction:
     { title: 'Scott Hall',
       direction: 'To Livingston Student Center',
       predictionAvailable: true,
       predictions: [Array] } },
  { routeTitle: 'New Brunsquick 1 Shuttle',
    routeTag: 'w1',
    prediction:
     { title: 'Scott Hall',
       direction: 'Loop',
       predictionAvailable: true,
       predictions: [Array] } } ]
```
# Parameters
Using the included functions is completely reliant on passing in the correct parameters which must be strings. Each function makes a request to the appropriate rutgers api endpoint and if the parameters you pass in to the methods are not correct, you won't get correct results.

Here's a full list of route titles/tags and stop titles/tags as specified by the rutgers api. These are the exact parameters you should be using when using rutgersjs

### Route Parameters
| Route Title  | Route Tag |
| ------------- | ------------- |
| Kearney/Harrison | kearney |
| Penn Station Local | penn |
| Penn Station Express | pennexpr |
| Midnight Express Penn Station | mdntpenn |
| Campus Connect | connect |
| A | a |
| B | b |
| C | c |
| EE | ee |
| F | f |
| H | h |
| LX | lx |
| REX B | rexb |
| REX L | rexl |
| All Campuses | s |
| New Brunsquick 1 Shuttle | w1 |
| New Brunsquick 2 Shuttle | w2 |
| Weekend 1 | wknd1 |
| Weekend 2 | wknd2 |
| RBHS/Hospital | rbhs |
| Housing Shopping Shuttle | housing |
| Campus Connect Express | ccexp |

### Stop Parameters
| Stop Title  | Stop Tag |
| ------------- | ------------- |
| Boyden Hall | boydhall |
| NJIT | njit |
| Harrison Ave & Passaic Ave | harrpass |
| Frank E. Rodgers Blvd and Cleveland Ave | frodclev |
| Kearny Ave & Dukes St. | kearduke |
| Kearny Ave and Bergen Ave | kearberg |
| Kearny Ave and Quincy St | kearquin |
| Kearny Ave and Midland Ave | kearmidl |
| Kmart | kmart |
| ShopRite | shoplite |
| Penn Station | pennstat |
| Penn Station Night | pennstat_nt |
| Medical School | medischo |
| Hospital | hosp |
| Bergen Bldg (back) | bergbldg |
| Dental School | dentschl |
| 180 W Market St | mark180 |
| ICPH | icph |
| Blumenthal Hall | blumhall |
| Boyden Hall | boyd |
| Penn Station Backside | pennback |
| Boyden Hall | boydhall_c |
| ICPH | icph_e |
| Bergen Building | bergbuil |
| Medical School (Arrival) | medischo_a |
| ECC | ecc |
| CLJ | clj |
| Washington Park | washpark |
| Broad St | broad |
| University North | univnort |
| Physical Plant | physplan |
| Scott Hall | scott |
| Student Activities Center | stuactcntr |
| Visitor Center | lot48a |
| Stadium | stadium_a |
| Werblin Back Entrance | werblinback |
| Hill Center | hillw |
| Science Building | science |
| Library of Science | libofsciw |
| Busch Suites | buschse |
| Busch Student Center | busch_a |
| Buell Apartments | buells |
| Werblin Main Entrance | werblinm |
| College Avenue Student Center | rutgerss_a |
| Quads | quads |
| Library of Science | libofsci |
| Livingston Plaza | beck |
| Livingston Student Center | livingston_a |
| Allison Road Classrooms | allison |
| Hill Center | hilln |
| Train Station | traine |
| Paterson Street | patersons |
| Rockoff Hall | rockoff |
| Public Safety Building South | pubsafs |
| Red Oak Lane | redoak_a |
| Lipman Hall | lipman |
| Food Sciences Building | foodsci |
| Biel Road | biel |
| Henderson | henders |
| Katzenbach | katzenbach |
| Gibbons | gibbons |
| College Hall | college_a |
| Public Safety Building North | pubsafn |
| Liberty Street | liberty |
| Paterson Street | patersonn |
| Train Station | trainn_a |
| Zimmerli Arts Museum | zimmerli |
| Red Oak Lane | redoak |
| Buell Apartments | buel |
| Davidson Hall | davidson |
| Bravo Supermarket | newstree |
| Allison Road Classrooms | allison_a |
| Rockoff Hall | rockhall |
| Train Station | traine_a |
| Student Activities Center | stuactcntrs |
| Zimmerli Arts Museum | zimmerli_2 |
| Student Activities Center | stuactcntrn_2 |
| Nursing School | nursscho |
| Colony House | colony |
| Train Station | trainn |
| College Avenue Student Center | rutgerss |
| Busch Student Center | busch |
| Livingston Student Center | livingston |
| College Hall | college |
| Student Activities Center | stuactcntrn |
| RBHS Piscataway Hoes Lane | pischoes |
| Clinical Academic Building | clinacad |
| Robeson Center on Bleeker St | robecent |
| ShopRite | shoprite |
| Walmart | walmart |