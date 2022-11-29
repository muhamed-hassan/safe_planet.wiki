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

### Think about [architectural components](https://en.wikipedia.org/wiki/Software_architecture) as [lego cubes](https://en.wikipedia.org/wiki/Lego) whether they're within the same network range (1 system boundary) or between multiple networks (multiple cooperated systems boundaries)

***

### Common components: 
* App ([Rest API services](https://en.wikipedia.org/wiki/Representational_state_transfer)), `[Hint: Has interface for integration with components within the same system boundary or other systems via certain techniques, just plan mate 😇 and avoid waste in resources (human factors are outside of the formula, use science to decrease the cost of the paid bills as much as you can later)]`: hexagonal
* App (Scheduled Jobs), `[Hint: Replication is NOT ALLOWED with this component, just 1 replica fits the business need besides it is effective and efficient 👌]`: If you have enough theoretical background, then you can utilize this component to generate necessary analytics from large data volumes if needed and other techniques to save disk storage and separate data-read from data-write with minimal possible cost - just use it in another time like 00.00 where there is no live traffic (distribute CPU load over the data storage server) from the end users on the system to do the data-read and data-write on the data storage, OR send emails (Mail server: considered as another system outside your system's boundary. Think of it as another black box who has interface for integration) to end users (Example: Divide emails into batches, then iterate over each batch. On each iteration launch the batch request to the mail server. Check their APIs docs first or even contact them to maximize the effectiveness and efficiency. Sleep the main thread for 5 secs between each batch request (lighten the load over the mail server) to avoid something like DDOS attack on the mail server because it'll bring the mail server down), preparing reports asynchronously (Example: accept report request via frontend channels => Mark the report status as 'in progress' => Prepare it asynchronously at another time, Mark the report status as 'completed' as the report status is changed => then the user can read the raw data using frontend channels => then format the report according to a suitable user experience [determined via the UI/UX Designer]) or other use cases [just use your bloody hell brain 🧠 sweet heart 😘]
* Data storages ([relational](https://en.wikipedia.org/wiki/Relational_database) or [non-relational](https://en.wikipedia.org/wiki/NoSQL) databases): vertical cylinder
* [Message brokers](https://en.wikipedia.org/wiki/Message_broker) (ActiveMQ, RabbitMQ, Kafka, ...): horizontal cylinder
* [Load balancers](https://en.wikipedia.org/wiki/Load_balancing_(computing))
* [Proxy](https://en.wikipedia.org/wiki/Proxy_server)

***

Justification identifies terrorists (thieves) which resides inside the industry worldwide when they try to misuse those components on the cost of human lives without using the theories which get acquired from universities worldwide.

Those terrorists (thieves) are building fucken toys which are the opposite of all the theories which get taught via universities worldwide that are supported by governments ([civilization](https://en.wikipedia.org/wiki/Civilization)) worldwide, Which means waste of resources in both human and money level.

Our last hope in our children in the future, maybe 100 years later or so, when those ignorant fagot licentious thieves terrorists got vanished via security authorities ([UN](https://en.wikipedia.org/wiki/United_Nations) elite [special forces](https://en.wikipedia.org/wiki/Special_forces) 🦇 **[BLACK-OPS]**) worldwide. 

**Sample of GUARDIANS**
![guardians](https://github.com/muhamed-hassan/safe_planet/blob/master/docs/guardians.jpg)

***

Do not use [horizontal scaling](https://en.wikipedia.org/wiki/Scalability#Horizontal_or_scale_out) in `testing environment`, just 1 replica is enough which means saving some money like power consumption (electricity bill) and others not on the cost of human lives as those fagot licentious thieves terrorists (thieves) in the industry do. We postpone this step till `production environment` for high availability and stability and others.

**Hint:** [vertical scaling](https://en.wikipedia.org/wiki/Scalability#Vertical_or_scale_up) for those components should be planned first, because there is a difference between testing and production environments, also be aware that `production environment` shall be constructed upon finishing the development of the required software and verifying it via the Testers (QA Stuff). At this moment the successful developed verified software shall be replicated from `testing environment` to the newly constructed `production environment`, then the Testers (QA Stuff) have to do a [regression test](https://en.wikipedia.org/wiki/Regression_testing) round to double check its usability and stability before declaring the end of the project and close the deal, then the final end users will be ready to use the service.

**Timing matters to reduce the bills based on science which get acquired from universities worldwide not as those fagot licentious thieves terrorists (thieves) in the industry do on the cost of the human lives.**

***

### Example upon need and Justified use cases:

### Deconstruct the `testing environment` upon moving and stabilization in `production environment` and going live, the bare metal of `testing environment` should be cleaned and maintained for future projects after that.

### Planned components in `testing environment` before diagraming [TODO...]
* Frontend (Web and mobile)
* Proxy
* APP-x_1, .., APP-x_N, APP-y_1, .., APP-y_N, ...
* MB_1, .., MB_N
* DS_1, .., DS_N

Sample connectors between those components.

Where APP is defined as REST API service(s).

Where MB is defined as Message broker from a certain type according to a certain use case.

Where DS is defined as data storage and it could be either relational or non relational database according to a certain use case.

***

### Example upon need and Justified use cases:

### Be aware that `production environment` shall be constructed upon finishing the development of the required software and verifying it via the Testers (QA Stuff). At this moment the successful developed verified software shall be **replicated** from `testing environment` to the newly constructed `production environment`, then the Testers (QA Stuff) have to do a [regression test](https://en.wikipedia.org/wiki/Regression_testing) round to double check its usability and stability before declaring the end of the project and close the deal, then the final end users will be ready to use the service.

### Planned components in `production environment` before diagraming [TODO...]
* Frontend (Web and mobile)
* Proxy
* LB_1, .., LB_2
* APP-x_1, .., APP-x_N, APP-y_1, .., APP-y_N, ...
* MB_1, .., MB_N
* DS_1, .., DS_N

Sample connectors between those components.

Where LB is defined as Load Balancer => Useful with replication AKA needed component - Works in front of APPS of same type - so plan the design well first.

Where APP is defined as REST API service(s).

Where MB is defined as Message broker from a certain type according to a certain use case.

Where DS is defined as data storage and it could be either relational or non relational database according to a certain use case.
