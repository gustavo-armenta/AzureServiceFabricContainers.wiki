### The Moby Project
It is the promise of Docker Team to break the monolithic source code on components so vendors can contribute implementations, swap components, and build custom packages. Some vendors are Rancher Labs, Joyent, Aqua Security.

### Docker Community Edition
* Docker Engine to build images, run container in current machine, create docker network and register container instance in internal docker network DNS.
* Docker Swarm to define hosts as managers or workers and execute the distributed deployment.
* Docker Compose to manage multi-containers defining networks, persistent data volumes, port mapping, and environment variables.

### Docker Enterprise Edition (Datacenter)
* Management of all app resources from a single web admin UI
* LDAP/AD integration to bring your company directory and user accounts
* Role Based Access Control (none, view only, container lifecycle, admin)
* Image signing reduces risk of external parties tampering your image repository
* Image security scanning reports well-known vulnerabilities on third-party code library version
* Rolling upgrades with rollback support
* Secrets management writes the secrets in an in-memory file with the contents encrypted to reduce the risk of leaks.

### Google Kubernetes
It is an open source project with many of Docker CE and EE features. It has a different API than Docker products.

### Microsoft
* Visual Studio 2017 supports full framework in windows container without running web.config transformations.
* Visual Studio 2017 supports core framework in linux container
* Visual Studio 2017 is adding core framework in windows container 
* Windows Server 2016 supports Docker Engine
* Windows Server 2016 is adding Docker Swarm
* Azure Container Service Engine is an open source github project (acs-engine) allowing to create clusters of Swarm, Kubernetes, or similar products. There is a sample template for linux in azure-quickstart-templates, they will provide another template for windows