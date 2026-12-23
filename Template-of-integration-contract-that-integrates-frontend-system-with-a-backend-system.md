# Can be applied when designing RESTful web service(s) (consumers) whether the frontend system is web 🖥️ or mobile 📱:

Implemented as a set of RESTful clients.

***

- **Client:** `ClientName`
- **[HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** Endpoint-URI
- **[Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)**
  - [Query string](https://en.wikipedia.org/wiki/Query_string) if any: `key_1=value_1& .. & key_N=value_N`
    - key_1 => data type
    - ..
    - key_N => data type
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}`
    - Validation requirements per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
  - [Media type](https://en.wikipedia.org/wiki/Media_type)
- **[Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)**
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}`
  - [HttpStatus:](https://en.wikipedia.org/wiki/HTTP#Status_code) [`Hint`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 

***

Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.

***
***

![736649514-2b0372a1-8386-441a-80ad-b89740c01e92](https://github.com/user-attachments/assets/5081d81f-0811-4919-89be-0df99e3bdf6b)
