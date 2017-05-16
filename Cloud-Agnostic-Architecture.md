Cloud Agnostic
* Build binaries
* Build webdeploy packages
* Build container

Create Infrastructure
* Azure Resource Manager
* Amazon CloudFormation
* Google Cloud Resource Manager
* VMware vSphere Automation SDK
* CloudFoundry BOSH

Publish Container
* Azure Container Registry
* Amazon EC2 Container Registry
* Google Container Registry
* VMware Harbor
* CloudFoundry does not provide a container registry service

Run Container
* Azure Service Fabric (fabric package, end of 2017 will support docker compose)
* Amazon EC2 Container Service (ecs-cli compose translates docker compose to amazon api)
* Google Container Engine (kubernetes)
* VMware vSphere Integrated Containers (docker compose) [might not support windows containers yet]
* CloudFoundry Diego dockerapplifecycle (no docker compose or any orchestrator) [might not support windows containers yet]