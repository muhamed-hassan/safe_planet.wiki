![nginx-0ef5e820eb45d12f414f831b613d1d52](https://github.com/user-attachments/assets/44a2ee12-038a-43a6-adbb-40119de3e790)

* Useful with replication upon the usage of [horizontal-scaling](https://en.wikipedia.org/wiki/Scalability#Horizontal_or_scale_out)

* If [virtualization](https://en.wikipedia.org/wiki/Virtualization) model is adopted to the entire system, then the recommended [load balancer](https://en.wikipedia.org/wiki/Load_balancing_(computing)) will be [`Ngnix`](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/#official-debian-ubuntu-packages) installed inside a Linux [VM](https://en.wikipedia.org/wiki/Virtual_machine) packed by [`Ubuntu Server LTS 64 bits version`](https://en.wikipedia.org/wiki/Ubuntu) installation

* If [containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) model is adopted to the entire system, then the recommended [load balancer](https://en.wikipedia.org/wiki/Load_balancing_(computing)) will be [`ingress-nginx`](https://github.com/kubernetes/ingress-nginx) with installation [guide](https://kubernetes.github.io/ingress-nginx/deploy/)

* Load balancer is added in-front-of REST-API-services from the same type in [`production environment`](https://github.com/muhamed-hassan/safe_planet/wiki/Notes-regarding-%22production-environment%22) to route the requests from the proxy-component to them properly via LB.

***

![451333-landscape-sea-rocks-trees-clouds-sunset-sky-water](https://github.com/user-attachments/assets/76bc4a62-9a71-4f5c-b193-295113ee6543)
