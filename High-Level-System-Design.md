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
        - [End-to-End flow: Sequence Diagram](#end-to-end-flow-of-Alexa-skill-sequence-diagram)
* [Costs](#cost)

### Definitions and Acronyms
- AQI: Air Quality Index
- WAQI: [The World Air Quality Index project](https://waqi.info/)
- AWS: Amazon Web Services
- API: Application Program Interface
- CityFeed: A city feed represents the collection of air quality data reported by stations within a city(or in certain cases a Mexican States). For example, if Mexico city has "N" number of stations, Mexico's CityFeed would represent Mexico a single city, which all the Air Quality data from these "N" stations.
- DTO: Data Transfer Object
- [Lambda](https://aws.amazon.com/lambda/): AWS solution to runcode in a serverless fashion(no servers required).
- Amazon Echo: Is a hands-free speaker you control with your voice.
- MIT License: Permissive License by Massachusetts Institute of Technology used in open-source projects.

### Abstract
This project aims to use public data of air quality stations locate in Mexico, and use this data to send it from a amazon echo petition to a given user in a near-real time fashion. The system will be Cloud base and data only be published to public when it is request.
 
### Goal/Objectives
Provide a suitable system architecture which would freely provide near-real time data regarding air quality in Mexico. This will allow users to get information about air quality and allowing them to knowingly take actions to safeguard their health, *for instance deciding not to go out if air quality is not good, or doing outdoors activities when air quality is good*. Provided AQI will use the AQI US-EPA 2016 standar. This high level design does not intend to dive into specifics of implementation of the presented components.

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
- WAQI's data seems presented as "real-time", however there's no confirmed update frequency for specific cities.
- There's no know push method to listen for data changes in WAQI's API, so we "pull" via GET HTTP request.

### Supported use-cases
- System is able to access AQI data from WAQI's programmatic API.
- Users can ask from amazon echo
- The users that ask information from amazon echo can access a voice message that containing the AQI, Air Pollution Level(Good, Moderate, Unhealthy for sensitive groups, Unhealthy and Very Unhealthy) according to the [AQI scale](https://aqicn.org/scale/).
- System is able to publish voice message in amazon echo.

### Out of scope
- Any form of user data collection: no data will be collected in this project.
- Messages specific to an individual "station" within a city.
- Notifications on areas that are not located in Mexico.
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
- Error handling flow: Consider user of aws step functions or equivalent, to proper handle failure of the components within the systems.
- Mobile notifications: send a SMS and notification in Alexa app about Air quality.

#### Architecture Diagram

#### Diagram

#### Owned components

#### End-to-end flow of Alexa skill sequence diagram

### Costs