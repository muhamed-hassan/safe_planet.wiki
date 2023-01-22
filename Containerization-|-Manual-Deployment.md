# Tools to start over lovely [bare metal](https://en.wikipedia.org/wiki/Bare_machine) strong 💪 hardware:

* **Master Brain:** [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes)
  - [Tutorials](https://kubernetes.io/docs/tutorials/) 

* **[Containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) Runtime (Wrapper around deployable package):** [Docker](https://en.wikipedia.org/wiki/Docker_(software)) 
  - Mini-vm for saving costs no more. Don't over-think it. To construct an up and running a [container](https://en.wikipedia.org/wiki/OS-level_virtualization)

* [**Runtime:**](https://github.com/muhamed-hassan/safe_planet/wiki/Containerization-%7C-Manual-Deployment#runtime-of-developed-applications) 
  - Which will contain the deployable package that will be an executable later and will be able to serve requests upon being healthy available

* **Deployable package:** `This part is variable over time` 
  - the **Senior System admin [Linux Based]** will need to move this one from his/her local laptop after building the latest package locally from the [SCM](https://en.wikipedia.org/wiki/Source_Code_Control_System) server using specific commands and the final outcome will be a `docker image`, then 
  - he/she has to move this image to the `testing environment` where `Kubernetes` resides 😜 then 
  - run the [container](https://en.wikipedia.org/wiki/OS-level_virtualization) from this image in a healthy available state

***

## Runtime of developed applications: 

* Backend (Java, Spring-Boot): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment) 

* Web Frontend (JavaScript, React): [Nodejs](https://en.wikipedia.org/wiki/Node.js)

* Mobile Frontend (Java, Android SDK): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment)

***

## Hints upon Docker usage in different environments:

* Use [base image](https://docs.docker.com/build/building/base-images/) wisely when writing [`Dockerfile`](https://docs.docker.com/engine/reference/builder/), because it affects on the image building time AKA transmitting fucken bloody hell a lot of [packets](https://en.wikipedia.org/wiki/Internet_Protocol_version_4#Packet_structure) over the network
  - Base image selection is based on less size and effectiveness like reviews and its robustness in different environments using a registry called [Docker Hub](https://hub.docker.com/).

* Read a bit in [image layers](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/) to optimize the image as much as you can (less layers is better)

