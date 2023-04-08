Be aware that `production environment` shall be constructed upon finishing the development of the required software and verifying it via the Testers (QA Stuff). 

At this moment the successful developed verified software shall be **replicated** from `testing environment` to the newly constructed `production environment`, then the Testers (QA Stuff) have to do a [regression test](https://en.wikipedia.org/wiki/Regression_testing) round **`ticket by ticket`** to double check its usability and stability before declaring the end of the project and close the deal, then the final end users will be ready to use the service.

***

# Planned components in `production environment`:

Draw connectors between those components according to your plan.

* Frontend (WEB and MOBILE)
* Proxy
* LB_1, LB_2, ...
* APP-x_1, .., APP-x_N, APP-y_1, .., APP-y_N, ...
* APP-x, APP-y, ...
* MB-x, MB-y, ...
* DS-x, DS-y, ...

Where LB is defined as Load Balancer.

Where APP is defined according to a certain use case as: 
* a REST API service ([2 - n] Replicas) OR 
* a Scheduled Job (1 Replica) 

Where MB is defined as Message broker from a certain type according to a certain use case (check the [notes](https://github.com/muhamed-hassan/safe_planet/wiki/Message-Broker-Guideline) regarding this type).

Where DS is defined as data storage and it could be either relational or non relational database according to a certain use case.

***

### **`Abstract Example:`**
![Production Environment](https://user-images.githubusercontent.com/17825804/205353089-3184eb90-69fb-4f92-a158-d3c8eeb1c1be.png)