[What is a load balancer?](https://en.wikipedia.org/wiki/Load_balancing_(computing))

***

**Usage hint:**
* If [virtualization](https://en.wikipedia.org/wiki/Virtualization) model is adopted to the entire system, then the recommended load balancer will be [`Ngnix`](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/#official-debian-ubuntu-packages) installed inside a Linux VM packed by [`Ubuntu Server LTS 64 bits version`](https://ubuntu.com/download/server) installation
* If [containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) model is adopted to the entire system, then the recommended load balancer will be [`ingress-nginx`](https://github.com/kubernetes/ingress-nginx) with installation [guide](https://kubernetes.github.io/ingress-nginx/deploy/)