# [Separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns), [modularity](https://en.wikipedia.org/wiki/Modularity), [SRP](https://en.wikipedia.org/wiki/Single-responsibility_principle), [KISS](https://en.wikipedia.org/wiki/KISS_principle) design principles are followed HERE.

## Application layers:

### Base package is "app"

* Web layer:
  - Where REST APIs reside along with validations to any inputs to this app.
    - API:
      - is responsible to handle business operations over a certain resource (primary-db-entity).
      - contains a set of RESTful endpoints.
      - named as `<DbEntityName>Controller`
      - a class is made for each API
    - A web-model wraps the body of http-request.
      - named as `<DbEntityName> + [CreateModel | ReadModel | ( UpdateModel | ReadModelForUpdate ) ]`
    - It contains a validator for each controller
      - named as `<DbEntityName>Validator`
      - accumulates the errors of validating the web-model
    - It contains a transformer of data-transfer-model to a primary-db-entity and vice versa.
      - named as `<DbEntityName>Transformer`
    - It contains an error handler that handles any unchecked exception that might occur through the request / response journey as moving through the application layers to do the business operation.
      - has a custom accumulated validation exception that is translated later as a bad-request-400.
  - package layout:
    - web
      - controllers
        - models
        - transformers
        - validators
        - error_handler

* Domain layer:
  - Where business logic of the app resides which might be:
    - **simple** as doing business transactions with DB or 
      - A class is made to handle business operations per primary-db-entity
        - named as `<DbEntityName>Service`
        - it [composes](https://en.wikipedia.org/wiki/Object_composition) n repositories that acts as a [facade](https://en.wikipedia.org/wiki/Facade_pattern) in front of other repositories 
          - 1 repository that interacts with the primary-db-entity
          - the other repositories interacts with other non-primary-db-entities or secondary-db-entities (the ones that belongs to the primary ones)
    - **complex** as including messaging or scheduled-jobs as well.
  - Contains a package for custom unchecked exceptions or other unchecked exceptions that might be thrown based on the business need to be handled later in the next layer (WEB layer).
    - Translated as Data-not-found or Bad-request.
  - package layout:
    - domain
      - exceptions
      - jobs
      - messaging
          - consumers
          - producers

* Persistence layer:
  - Where CRUD-control-files of primary entities reside as below:
    - a directory holds primary entities along with their supporting secondary entities and
    - a directory holds a repository to each primary entity.
      - named as `<DbEntityName>Repository`
        - a function is named as `(find | update | delete) <WHAT_THE_FUNCTION_DO>`
  - [DAO pattern used in repositories for each DB table](https://en.wikipedia.org/wiki/Data_access_object)
  - package layout:
    - persistence
      - entities
      - repositories

* Infrastructure layer:
  - Holds configurations as SecurityConfigurations, JmsConfigurations, ..., etc.
  - package layout:
    - infrastructure
      - configurations (it contains a sub-package for each configurations type as security, messaging, ..., etc)

***

# Forms of application layers:

## With web-interface:

![App layers with web-interface](https://github.com/user-attachments/assets/802d28af-903e-4753-b943-f7370e4eb81b)

## Without web-interface:

![App layers without web-interface](https://github.com/user-attachments/assets/37744fc3-e7a3-4c86-9adb-5024fe9e8a5d)
