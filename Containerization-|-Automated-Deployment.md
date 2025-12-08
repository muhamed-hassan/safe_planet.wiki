# Tools to start over lovely bare [metal strong](https://en.wikipedia.org/wiki/Bare_machine) 💪 hardware:

* **Master Brain:** [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes)
  - [Tutorials](https://kubernetes.io/docs/tutorials/)

* **[Containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) Runtime (Wrapper around deployable package):** [Docker](https://en.wikipedia.org/wiki/Docker_(software)) 
  - Mini-VM for saving costs no more. Don't over-think it. To construct an up and running a [container](https://en.wikipedia.org/wiki/OS-level_virtualization)

* **[Runtime:](https://github.com/muhamed-hassan/safe_planet/wiki/Containerization-%7C-Automated-Deployment#runtime-of-developed-applications)** 
  - Which will contain the deployable package that will be executable later and will be able to serve requests upon being healthy available

* **[Build Server](https://github.com/muhamed-hassan/ci-cd-template/wiki#build-server) with [Jenkins](https://en.wikipedia.org/wiki/Jenkins_(software)) installed:** 
  - [CI/CD](https://en.wikipedia.org/wiki/CI/CD) periodical deployment delivery pipeline should be planned and built via a **Senior System Admin [Linux Based]** for effective stable delivery according to a certain plan to the `testing environment`
    - Deployment occurs at the end of each [sprint](https://github.com/muhamed-hassan/safe_planet/wiki/Sprint) using the `master-branch` from [SCM](https://en.wikipedia.org/wiki/Source_Code_Control_System) server via a **Junior System Admin [Linux Based]**
  - Using a [`Jenkinsfile`](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)

***

## Runtime of developed applications: 

* Backend (Java, Spring-Boot): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment) 

* Web Frontend (JavaScript, React): [Nodejs](https://en.wikipedia.org/wiki/Node.js)

***

## Hints upon Docker usage in different environments:

* Use [base image](https://docs.docker.com/build/building/base-images/) wisely when writing [`Dockerfile`](https://docs.docker.com/engine/reference/builder/), because it affects on the image building time AKA transmitting fucken bloody hell a lot of [packets](https://en.wikipedia.org/wiki/Internet_Protocol_version_4#Packet_structure) over the network
  - Base image selection is based on less size and effectiveness like reviews and its robustness in different environments using a registry called [Docker Hub](https://hub.docker.com/).

* Read a bit in [image layers](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/) to optimize the image as much as you can (less layers is better)

