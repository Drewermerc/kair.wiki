# Kair high level system design
### Content
* [Definitions and Acronyms](#definitions-and-acronyms)
* [Abstract](#abstract)
* [Goal/Objectives](#goalobjectives)
    - [StakeHolders](#stakeholders)
* [Assumptions](#assumptions)
* [Limitations & Unknowns](#limitations--unknowns)
* [Out of Scope](#out-of-scope)
* [Proposal](#proposal)
    - [Architecture](#architecture)
        - Phase 1: Description
        - Phase 2: Next Steps
        - [Architecture Diagram Description](#architecture-diagram)
        - Architecture Diagram
        - [External Components](#external-components)
        - [Owned Components](#owned-components)
* [Costs](#cost)

### Definitions and Acronyms
- AQI: Air Quality Index
- WAQI: [The World Air Quality Index project](https://waqi.info/)
- AWS: Amazon Web Services
- API: Application Program Interface
- CityFeed: A city feed represents the collection of air quality data reported by stations within a city(or in certain cases a Mexican States). For example, if Mexico city has "N" number of stations, Mexico's CityFeed would represent Mexico a single city, which all the Air Quality data from these "N" stations.
- [Lambda](https://aws.amazon.com/lambda/): AWS solution to runcode in a serverless fashion(no servers required).
- Amazon Echo: Is a hands-free speaker you control with your voice.
- MIT License: Permissive License by Massachusetts Institute of Technology used in open-source projects.

### Abstract
This project aims to use public data of air quality stations locate in Mexico, and use this data to send it from a amazon echo petition to a given user in a real time fashion. The system will be Cloud base and data only be published to public when it is request.
 
### Goal/Objectives
Provide a suitable system architecture which would freely provide real time data regarding air quality in Mexico. This will allow users to get information about air quality and allowing them to knowingly take actions to safeguard their health, *for instance deciding not to go out if air quality is not good, or doing outdoors activities when air quality is good*. Provided AQI will use the AQI US-EPA 2016 standard. This high level design does not intend to dive into specifics of implementation of the presented components.

Additionally, this project targets the open-source software development community, to share code of this project, as long as guidance/practice used in its development.

#### Stakeholders
- Project owner: [@Drewermerc](https://github.com/Drewermerc)
- Users: Anyone interested in using this system with the intention of receiving air quality information in a supported area(Mexico)
- Open-source community: Anyone interested in using this software for terms allowed by MIT License.

### Assumptions
- This is a **high level** design, is not meant to hold specifics of implementation of presented components on this system.
- Each "City feed" represents all the stations within a Mexican city or in certain cases a Mexican state.
- Mexico city is an exception and counts as 16 "feeds" due to it's town hall("delegaciones") system.
- Data obtained from the **World Air Quality Project** programmatic API is consider the **Source of truth**.
- Data communication between components will be by using DTOs. 
- As per WAQI's terms ["The data can not be redistributed as cache or archived data"](https://aqicn.org/api/tos/), however the way system stores data is to detect changes, and does not redistribute cache or archive data, only new information is published.

### Limitations & Unknowns
- WAQI's data seems presented as real time, however there's no confirmed update frequency for specific cities.
- There's no know push method to listen for data changes in WAQI's API, so we "pull" via GET HTTP request.

### Supported use-cases
- System is able to access AQI data from WAQI's programmatic API.
- Users can ask from amazon echo
- The users that ask information from amazon echo can access a voice message that containing the AQI, Air Pollution Level(Good, Moderate, Unhealthy for sensitive groups, Unhealthy and Very Unhealthy) according to the [AQI scale](https://aqicn.org/scale/).
- System is able to publish voice message in amazon echo.

### Out of scope
- Any form of user data collection: no data will be collected in this project.
- Messages specific to an individual "station" within a city.
- Search/Lookup functionalities
- Error handling
- Retry mechanisms
- As system will be divided in multiple development phases, Cost calculation won't be updated from initial calculation, which represents a Worst Case Scenario.

## Proposal

### Architecture
The system will use a Serverless approach using AWS. Architecture will be developed in multiple **phases**. This document covers **Phase 1**, although details for upcoming are considered **out of scope**, note for next steps will be considered as **Phase 2**.

#### Phase 1: Description
Relies on Amazon echo events to trigger a call to the data source, and use AWS Lambdas and Alexa to deliver the data to its final destination. 

#### Phase 2: Next steps
The following are features considered for upcoming development.
- Error handling flow: Consider user of AWS step functions or equivalent, to proper handle failure of the components within the systems.
- Mobile notifications: send a SMS and notification in Alexa app about Air quality.

#### Architecture Diagram
In the following diagram find the components that are both external and part of the system. Note the folowing: The project will be divided in 2 phases. Duw to development limitations.

#### Diagram
[[diagrams/alexa-air-quality-skill.png]]

#### External components
- WAQUI API: Source of data through a JSON API, it is limited to 1000 request per second.

#### Owned components
- **Alexa Custom Skill:** This skill invoke Custom Skill Stream Handler Lambda and send a intent with information about which city will be process.

- **Custom Skill Stream Handler Lambda:** The lambda receive the intent and send the city name to WAQI et City Feed Lambda.

- **WAQI Get City Feed Lambda:**  This lambda performs one or more GET request to WAQI API to obtain data for single city feed.

#### Data structure
Sample WAQI API /feed/:city response

```
{
	"status":"ok",
	"data":
	{
		"aqi":73,
		"idx":404,
		"attributions":[{"url":"http://www.aire.df.gob.mx/",
		"name":"SINAICA - Sistema Nacional de Información de la Calidad del Aire en Mexico",
		"logo":"Mexico-CuidaMexico.png"},
		{"url":"http://sinaica.inecc.gob.mx/",
		"name":"INECC - Instituto Nacional de Ecolog\u0026iacute;a y Cambio Clim\u0026aacute;tico",
		"logo":"Mexico-INECC.png"
	},
	{
		"url":"https://waqi.info/",
		"name":"World Air Quality Index Project"}],
		"city":
		{
			"geo":[19.42461,-99.119594],
			"name":"Merced, México, Mexico",
			"url":"https://aqicn.org/city/mexico/mexico/merced"
		},
		"dominentpol":"o3",
		"iaqi":
		{
			"co":
			{
				"v":10
			},
			"h":
			{
				"v":38
			},
			"no2":
			{
				"v":23.2
			},
			"o3":
			{
				"v":72.5
			},
			"p":
			{
				"v":1025.1
			},
			"pm10":
			{
				"v":55
			},
			"pm25":
			{
				"v":107
			},
			"so2":
			{
				"v":4.3
			},
			"t":
			{
				"v":22.7
			},
			"w":
			{
				"v":6
			}
		},
		"time":
		{
			"s":"2020-08-15 14:00:00",
			"tz":"-05:00","v":1597500000,
			"iso":"2020-08-15T14:00:00-05:00"
		},
		"forecast":
		{
			"daily":
			{
				"o3":
				[
					{
						"avg":16,
						"day":"2020-08-13",
						"max":35,
						"min":7
					},
					{
						"avg":17,
						"day":"2020-08-14",
						"max":37,
						"min":6
					},
					{
						"avg":19,
						"day":"2020-08-15",
						"max":42,
						"min":6
					},
					{
						"avg":21,
						"day":"2020-08-16",
						"max":46,
						"min":6
					},
					{
						"avg":19,
						"day":"2020-08-17",
						"max":49,
						"min":2
					},
					{
						"avg":22,
						"day":"2020-08-18",
						"max":49,
						"min":6
					},
					{
						"avg":19,
						"day":"2020-08-19",
						"max":49,
						"min":7
					}
				],
				"pm10":
				[
					{
						"avg":41,
						"day":"2020-08-13",
						"max":51,
						"min":27
					},
					{
						"avg":37,
						"day":"2020-08-14",
						"max":49,
						"min":22
					},
					{
						"avg":42,
						"day":"2020-08-15",
						"max":54,
						"min":34
					},
					{
						"avg":39,
						"day":"2020-08-16",
						"max":56,
						"min":28
					},
					{
						"avg":36,
						"day":"2020-08-17",
						"max":59,
						"min":24
					},
					{
						"avg":45,
						"day":"2020-08-18",
						"max":55,
						"min":27
					},
					{
						"avg":33,
						"day":"2020-08-19",
						"max":56,
						"min":17
					}
				],
				"pm25":
				[
					{
						"avg":95,
						"day":"2020-08-13",
						"max":116,
						"min":69
					},
					{
						"avg":109,
						"day":"2020-08-14",
						"max":153,
						"min":80
					},
					{
						"avg":117,
						"day":"2020-08-15",
						"max":157,
						"min":89
					},
					{
						"avg":101,
						"day":"2020-08-16",
						"max":146,
						"min":79
					},
					{
						"avg":64,
						"day":"2020-08-17",
						"max":116,
						"min":54
					},
					{
						"avg":85,
						"day":"2020-08-18",
						"max":145,
						"min":58
					}
				],
				"uvi":
				[
					{
						"avg":0,
						"day":"2020-08-14",
						"max":0,
						"min":0
					},
					{
						"avg":1,
						"day":"2020-08-15",
						"max":10,
						"min":0
					},
					{
						"avg":1,
						"day":"2020-08-16",
						"max":10,
						"min":0
					},
					{
						"avg":1,
						"day":"2020-08-17",
						"max":10,
						"min":0
					},
					{
						"avg":1,
						"day":"2020-08-18",
						"max":9,
						"min":0
					},
					{
						"avg":1,
						"day":"2020-08-19",
						"max":10,
						"min":0
					}
				]
			}
		},
		"debug":
		{
			"sync":"2020-08-16T05:28:03+09:00"
		}
	}
}
```

### Costs
Cities to support are in Mexico 

#### Monthly Cost (30 days)

##### Lambda detailed pricing ([see AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/))

- Memory: $0.0009765625 price per 192MB -> $0.0009765625 per 0.1875 GB
$0.1875 GB per 10 seconds = 1,875,000.00 GB
**1,875,000.00 GB per $0.000166667 = $31.25**

- request: **$0.20 per 1M request**

Combined: ssuming each lambda request lasted 10 seconds and used 128mb of memory during this execution. 
Duration cost per 1 Millon request: 1,875,000.00 GB per $0.000166667 = $31.25
Estimate combined cost of 1 Million request: $31.25 + 0.20 = **$31.45 USD**
