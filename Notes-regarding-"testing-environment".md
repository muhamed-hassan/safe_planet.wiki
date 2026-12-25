Deconstruct the `testing environment` upon moving and stabilization in `production environment` and going live. 

The bare metal of `testing environment` should be cleaned and maintained for future projects after that.

***

# Mathematical definition of tiered SOA architecture in `testing environment`:

### Draw connectors between those components according to your plan.

* Frontend (WEB or MOBILE)
* Proxy
* RS_1, .., RS_n ; 
  - Where n is the number of RESTful web services.
* SJ_1, .., SJ_x ; 
  - Where x is the number of the scheduled job apps.
* MB
* DS

Where RS is defined as a RESTful web service.

Where SJ is defined as a scheduled job app.

Where MB is defined as a message-broker that can hold n queues or m topics.

Where DS is defined as a data storage that utilizes a relational-database.

***

![Testing environment](https://github.com/user-attachments/assets/f40b95c7-0aa2-4332-a445-fa3f53d0150d)



