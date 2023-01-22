# Tools:

* [Eclipse IDE](https://en.wikipedia.org/wiki/Eclipse_(software))
  - master [terminal-view](https://en.wikipedia.org/wiki/Terminal_emulator) to have full control over time. 
  - **Usage:** `Windows > Show View > Terminal`
* To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)
* [Git](https://en.wikipedia.org/wiki/Git) 
  - master [terminal](https://en.wikipedia.org/wiki/Terminal_emulator) to have full control over time. 
  - don't use unnecessary commands, just what fits the need to get the job done. 
  - configure [ssh](https://en.wikipedia.org/wiki/Secure_Shell) for connectivity with [SCM](https://en.wikipedia.org/wiki/Source_Code_Control_System) server ([Github](https://en.wikipedia.org/wiki/GitHub), [Bitbucket](https://en.wikipedia.org/wiki/Bitbucket), ...)
* Connectors with other DBs and Message Brokers shall be used locally to maintain a stable data state and have full control over them, then shut them down if they are not needed to avoid a lot of computer's resources consumption ([CPU](https://en.wikipedia.org/wiki/Central_processing_unit), [RAM](https://en.wikipedia.org/wiki/Random-access_memory), [Disk](https://en.wikipedia.org/wiki/Hard_disk_drive) and [Network](https://en.wikipedia.org/wiki/Computer_network) IO)
* Connectors with [other systems (apps)](https://github.com/muhamed-hassan/system_integration_poc) shall be with an http-client that is built locally based on the [interface integration contract](https://github.com/muhamed-hassan/system_integration_poc/wiki/Interface-integration-contract) made of [JSON](https://en.wikipedia.org/wiki/JSON) 
  - JSON file represents a data exchange model. 
  - Besides [data types](https://en.wikipedia.org/wiki/Data_type) per language in bits representation shall be known in advance to do the proper mapping upon implementation.
* Nice website to generate [`Spring-Boot project skeleton`](https://start.spring.io/)
