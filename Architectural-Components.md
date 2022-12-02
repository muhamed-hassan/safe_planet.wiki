# Base theories from universities worldwide regardless of suggested references: 
## Mandatory prerequisites for effective `Java Architect`, beside consultation from universities worldwide upon need based on the needed use cases

* [Java Programming Language](https://en.wikipedia.org/wiki/Java_(programming_language))

* [Operating Systems](https://en.wikipedia.org/wiki/Operating_system)

* [Enterprise Information Systems](https://en.wikipedia.org/wiki/Enterprise_information_system)

* [Data Structures and Algorithms](https://en.wikipedia.org/wiki/Algorithms_%2B_Data_Structures_%3D_Programs)

* [Software Engineering](https://en.wikipedia.org/wiki/Software_engineering)

* [Information technology benefits and usages in our lifes](https://en.wikipedia.org/wiki/Information_technology)

* [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)

* [Database Systems](https://en.wikipedia.org/wiki/Database)

* [Linux](https://en.wikipedia.org/wiki/Linux)

* [Information Security](https://en.wikipedia.org/wiki/Information_security)

* [Digital design (circuits design)](https://en.wikipedia.org/wiki/Digital_electronics)

* [Computer Networks](https://en.wikipedia.org/wiki/Computer_network)

* [Distributed Computing](https://en.wikipedia.org/wiki/Distributed_computing)

* [Essence of Computer Programming](https://en.wikipedia.org/wiki/Computer_programming)

* [Essence of a Programming Language](https://en.wikipedia.org/wiki/Programming_language)

***

### Think about [architectural components](https://en.wikipedia.org/wiki/Software_architecture) as [Lego cubes](https://en.wikipedia.org/wiki/Lego) whether they're within the same network range (1 system boundary) or between multiple networks (multiple cooperated systems boundaries)

***

### Recommended diagramming software: [Visio](https://www.microsoft.com/en-ww/microsoft-365/visio/flowchart-software)

### To students for playing: You can draw it on [papers](https://en.wikipedia.org/wiki/Graph_paper) using a clean strong papers (A0 size) and [pencils](https://www.rotring.com/pens-pencils/pencils/) with high quality [rubbers](https://www.faber-castell.com/products) 

***

### Common components: 
* [Proxy](https://github.com/muhamed-hassan/safe_planet/wiki/Proxy-Guideline)
* [Load balancer](https://github.com/muhamed-hassan/safe_planet/wiki/Load-Balancer-Guideline)
* [App - REST API service (type)](https://github.com/muhamed-hassan/safe_planet/wiki/App-(REST-API-service)): hexagonal
* [App - Scheduled Job (type)](https://github.com/muhamed-hassan/safe_planet/wiki/App-(Scheduled-Job))
* [Data storage](https://github.com/muhamed-hassan/safe_planet/wiki/Data-storage-Guideline): vertical cylinder
* [Message broker](https://github.com/muhamed-hassan/safe_planet/wiki/Message-Broker-Guideline): horizontal cylinder

***

Justification identifies terrorists (thieves) which resides inside the industry worldwide when they try to misuse those components on the cost of human lives without using the theories which get acquired from universities worldwide.

Those terrorists (thieves) are building fucken toys which are the opposite of all the theories which get taught via universities worldwide that are supported by governments ([civilization](https://en.wikipedia.org/wiki/Civilization)) worldwide, Which means waste of resources in both human and money level.

Our last hope in our children in the future, maybe 100 years later or so, when those ignorant fagot licentious thieves terrorists got vanished via security authorities ([UN](https://en.wikipedia.org/wiki/United_Nations) elite [special forces](https://en.wikipedia.org/wiki/Special_forces) 🦇 **[BLACK-OPS]**) worldwide. 

**Sample of GUARDIANS**
![guardians](https://github.com/muhamed-hassan/safe_planet/blob/master/docs/guardians.jpg)

***

Do not use [horizontal scaling](https://en.wikipedia.org/wiki/Scalability#Horizontal_or_scale_out) in `testing environment`, just 1 replica is enough which means saving some money like power consumption ([electricity bills](https://en.wikipedia.org/wiki/Electricity_pricing)) and others not on the cost of human lives as those fagot licentious thieves terrorists (thieves) in the industry do. We postpone this step till `production environment` for high availability and stability and others.

**Hint:** [vertical scaling](https://en.wikipedia.org/wiki/Scalability#Vertical_or_scale_up) for those components should be planned first, because there is a difference between testing and production environments, also be aware that `production environment` shall be constructed upon finishing the development of the required software and verifying it via the Testers (QA Stuff). At this moment the successful developed verified software shall be replicated from `testing environment` to the newly constructed `production environment`, then the Testers (QA Stuff) have to do a [regression test](https://en.wikipedia.org/wiki/Regression_testing) round to double check its usability and stability before declaring the end of the project and close the deal, then the final end users will be ready to use the service.

**Timing matters to reduce the bills based on science which get acquired from universities worldwide not as those fagot licentious thieves terrorists (thieves) in the industry do on the cost of the human lives.**

***

### Deconstruct the `testing environment` upon moving and stabilization in `production environment` and going live, the bare metal of `testing environment` should be cleaned and maintained for future projects after that.

### Planned components in `testing environment`:
* Frontend (WEB and MOBILE)
* Proxy
* APP-x, APP-y, ...
* MB-x, MB-y, ...
* DS-x, DS-y, ...

Draw connectors between those components according to your plan.

Where APP is defined as a REST API service OR a Scheduled Job.

Where MB is defined as Message broker from a certain type according to a certain use case.

Where DS is defined as data storage and it could be either relational or non relational database according to a certain use case.

Abstract Example:
![Corporate Network  Testing Environment](https://user-images.githubusercontent.com/17825804/205249599-9d74b67b-8ad7-4c1c-9b2f-5ef7b434e06d.jpg)

***

### Be aware that `production environment` shall be constructed upon finishing the development of the required software and verifying it via the Testers (QA Stuff). At this moment the successful developed verified software shall be **replicated** from `testing environment` to the newly constructed `production environment`, then the Testers (QA Stuff) have to do a [regression test](https://en.wikipedia.org/wiki/Regression_testing) round to double check its usability and stability before declaring the end of the project and close the deal, then the final end users will be ready to use the service.

### Planned components in `production environment`:
* Frontend (WEB and MOBILE)
* Proxy
* LB_1, LB_2, ...
* APP-x_1, .., APP-x_N, APP-y_1, .., APP-y_N, ...
* APP-x, APP-y, ...
* MB-x, MB-y, ...
* DS-x, DS-y, ...

Draw connectors between those components according to your plan.

Where LB is defined as Load Balancer.

Where APP is defined as a REST API service ([2 - n] Replicas) OR a Scheduled Job (1 Replica - check the notes regarding this type) according to a certain use case.

Where MB is defined as Message broker from a certain type according to a certain use case.

Where DS is defined as data storage and it could be either relational or non relational database according to a certain use case.

Abstract Example:
![Corporate Network  Production Environment](https://user-images.githubusercontent.com/17825804/205256277-ddd8eceb-3c51-4f54-847f-a5d3f96f4a88.jpg)
