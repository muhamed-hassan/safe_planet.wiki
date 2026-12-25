Be aware that `production environment` shall be constructed upon finishing the development of the required software. 

At this moment the successful developed verified software shall be **replicated** from `testing environment` to the newly constructed `production environment`, then the final end users will be ready to use the service.

***

# Mathematical definition of microservices architecture in `production environment`:

### Draw connectors between those components according to your plan.

* Frontend (WEB or MOBILE)
* Proxy
* LB_1, .., LB_a ; Where a is the total number of RS
* RS_1-1, .., RS_1-r_1, .., RS_n-1, .., RS_n-r_n ; 
  - Where n is the number of RESTful web services ; 
  - Where r is the number of replicas of a certain type of a service.
* M_1, .., M_i ; 
  - Where i is the number of the messaging apps.
* SJ_1, .., SJ_x ; 
  - Where x is the number of the scheduled jobs apps.
* MB
* DS

Where LB is defined as Load balancer

Where RS is defined as a RESTful web service that represents some sort of business activity => ( [2 - N] Replicas )

Where M is defined as a messaging app that represents some sort of business activity. => ( 1 Replica )

Where SJ is defined as a scheduled job app that represents some sort of business activity => ( 1 Replica )

Where MB is defined as a message-broker that can hold n queues or m topics.

Where DS is defined as a data storage that utilizes a relational-database.

***

# Abstract example:

![Production Environment](https://github.com/user-attachments/assets/8fac5885-e010-4676-b6d9-7c131bb4d60b)

