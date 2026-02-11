# Can be applied when designing: 

* RESTful web service(s) (providers)
  - Implemented as a set of RESTful endpoints

* RESTful web service(s) (consumers)
  - Implemented as a set of RESTful clients

***

- **Controller / Client:** `ControllerName / ClientName` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html)
- **[HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** Endpoint-URI [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html)
- **[Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)**
  - [Query string](https://en.wikipedia.org/wiki/Query_string) if any: `key_1=value_1& ..& key_N=value_N` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html)
    - key_1 => data type
    - ..
    - key_N => data type
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestBody.html)
    - Validation requirements per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
  - [Media type](https://en.wikipedia.org/wiki/Media_type)
- **[Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)**
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
  - [HttpStatus:](https://en.wikipedia.org/wiki/HTTP#Status_code) [`Hint`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- **Data storage READ/ WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)]** [`Hint`](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
  - Details about required operations over the [data storage](https://github.com/muhamed-hassan/safe_planet/wiki/Data-storage-Guideline)
    - READ => No need to use DB transactions
    - WRITE => You have to use a DB transaction. [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html)
      - It's recommended to use `optimistic locking mechanism` during **data-write(update)** process
- **Semi data storage WRITE using [message brokers](https://en.wikipedia.org/wiki/Message_broker) => Used for asynchronous processing purposes AKA unblocking behavior to avoid holding end-user that uses frontend-channels 📱 💻 for a long time**
  - WRITE => You have to produce a message to a [message broker](https://en.wikipedia.org/wiki/Message_broker) to be processed later (Request/Reply Pattern).

> Endpoint request example: `curl is used`

> Endpoint response example: `curl is used`

***

Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.

***
***

![faroeislands_landscapephotography_6](https://github.com/user-attachments/assets/c82292a4-e619-4407-b554-c58efe3bde7f)

