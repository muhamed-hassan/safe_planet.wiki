# Tools to start over lovely bare metal strong 💪 hardware:

* **Master Brain:** [`Kubernetes`](https://kubernetes.io/)

* **[Containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) Runtime (Wrapper around deployable package):** [`Docker`](https://www.docker.com/) (mini-vm for saving costs no more, don't over-think it) to construct an up and running a [container](https://en.wikipedia.org/wiki/OS-level_virtualization)

* **Runtime:** Which will contain the deployable package that will be an executable later and will be able to serve requests upon being healthy available

* **Deployable package:** This part is variable over time, and the **Senior System admin [Linux Based]** will need to move this one from his/her local laptop after building the latest package locally from the [SCM](https://en.wikipedia.org/wiki/Source_Code_Control_System) server using specific commands and the final outcome will be a `docker image`, then he/she has to move this image to the `testing environment` where `Kubernetes` resides 😜 then run the container from this image in a healthy available state

***

## Runtime of developed applications: 

* Backend ([Java](https://en.wikipedia.org/wiki/Java_(programming_language)), [Sprint-Boot](https://en.wikipedia.org/wiki/Spring_Framework#Spring_Boot)): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment) 

* Web Frontend ([JavaScript](https://en.wikipedia.org/wiki/JavaScript), [React](https://en.wikipedia.org/wiki/React_(JavaScript_library))): [Nodejs](https://en.wikipedia.org/wiki/Node.js)

* Mobile Frontend ([Java](https://en.wikipedia.org/wiki/Java_(programming_language)), [Android SDK](https://en.wikipedia.org/wiki/Android_software_development)): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment)

***

## Hints upon Docker usage in different environments:

* Use base image wisely (based on less size and effectiveness like reviews and its robustness in different environments) when writing `Dockerfile`, because it affects on the image building time AKA transmitting fucken bloody hell a lot of packets over the network

* Read a bit in image layers to optimize the image as much as you can (less layers is better)

