# Tools to start over lovely bare metal strong 💪 hardware:

* **Master Brain:** [`Kubernetes`](https://kubernetes.io/)

* **Containerization Runtime (Wrapper around deployable package):** [`Docker`](https://www.docker.com/) (mini-vm for saving costs no more, don't over-think it) to construct an up and running [container](https://en.wikipedia.org/wiki/OS-level_virtualization)

* **Runtime:** Which will contain the deployable package that will be executable later and will be able to serve requests upon being healthy available

* **Build Server with [Jenkins](https://www.jenkins.io/) installed:** [CI/CD](https://en.wikipedia.org/wiki/CI/CD) pipeline should be planned and built via a **Senior DevOps Engineer [Linux Based]** for effective stable delivery according to a certain plan to the target environment like upon merging with `master-branch` a verified stable `feature-branch`

***

## Runtime of developed applications: 

* Backend ([Java](https://en.wikipedia.org/wiki/Java_(programming_language)), [Sprint-Boot](https://spring.io/projects/spring-boot)): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment) 

* Web Frontend ([JavaScript](https://en.wikipedia.org/wiki/JavaScript), [React](https://reactjs.org/)): [Nodejs](https://en.wikipedia.org/wiki/Node.js)

* Mobile Frontend ([Java](https://en.wikipedia.org/wiki/Java_(programming_language)), [Android SDK](https://developer.android.com/studio)): [JRE](https://en.wikipedia.org/wiki/Java_(software_platform)#Java_Runtime_Environment)

***

## Hints upon Docker usage in different environments:

* Use base image wisely (based on less size and effectiveness like reviews and its robustness in different environments) when writing `Dockerfile`, because it affects on the image building time AKA transmitting fucken bloody hell a lot of packets over the network

* Read a bit in image layers to optimize the image as much as you can (less layers is better)

