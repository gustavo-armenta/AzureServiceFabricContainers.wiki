## Distributed Architecture
### Goals
* Deploy 5-100 microservices. Every microservice might deploy separately or bundled.
* Scaleout 5-20 datacenters. Every datacenter is fully independent, outages in one datacenter must not break the service in other datacenters.
* Deploy in multiple environments (on-premise and many cloud providers)
* Onboarding a new datacenter should take less than one month so developers can start testing, and then be ready to take production traffic in less than 3 months.
* Reduce time spent doing DevOps in infrastructure issues (VM hardware, OS updates, software updates, network firewall)
* Reduce load balancer configuration changes
* Favor PaaS solutions as it delegates Security, Scaling, Fault Tolerance, Product Updates.

## Azure Service Fabric
**Advantages:**
* Progressive deployments going through 5 upgrade domains
* Autoscale based on CPU, Memory, Disk IO, Service Bus queue size
* Automated detection and replacement of a failed VM
* Automated installation of new Service Fabric bits
* Easy to rollout a new Operating System image
* Optional Application setup task runs as LOCAL SYSTEM. Its useful to install required software and certificates
* Application runs as NETWORK SERVICE, you can change it

**Disadvantages:**
* Requires at least 5 nodes to ensure availability during failover
* No custom domains. The workaround is hard. You need to register a CNAME record with a DNS provider, update ApplicationManifest.xml, update ServiceManifest.xml, update OwinCommunicationListener, and add a ServiceInstanceListener.

## Fabric Application Models
### Stateless Service
**Advantages:** None

**Disadvantages:**
* Developer takes dependency on Fabric SDK by extending class Microsoft.ServiceFabric.Services.Runtime.StatelessService
* Web Applications are owin self-hosted and the Visual Studio Project needs to be a Console Application

### Guest Executable
**Advantages:** None

**Disadvantages:**
* Web Applications are owin self-hosted and the Visual Studio Project needs to be a Console Application

### Container Service
**Advantages:**
* Images are stored in a private Docker Trusted Registry. It’s an extensibility point to try later other cloud technologies
* Developer does not take dependency on Fabric SDK
* No changes in Web App and Console App Visual Studio projects.

**Disadvantages:**
* Requires Windows 2016 Datacenter with Containers
* Cannot RDP or SMB to container
* Because of full isolation, EventSource events raised in container are not visible in host. Therefore every container needs to deploy a Diagnostics agent.

### Stateful Service
**Advantages:**
* Persistent data is stored in same machine running the service. Fast data access when logic hits same data partition. Transactions are supported.
* There is no need to use external data stores like SQL and No-SQL.

**Disadvantages:**
* Developer takes dependency on Fabric SDK by extending class Microsoft.ServiceFabric.Services.Runtime.StatefulService 
* Developer takes dependency on Fabric SDK by using interfaces under namespace Microsoft.ServiceFabric.Data.Collections  like IReliableDictionary and IReliableQueue
* Data belongs to the microservice, developer cannot write external clients to query data
* There is no API to do data aggregations (groupby, max, min, percentiles)
* There is no tooling to export data to other data sources like SQL DB or ElasticSearch.

## Fabric Reverse Proxy
**Advantages:**
* Runs on every node so it will scale fine. 
* Offload SSL encryption. External traffic uses https. Intra-communication uses http.

**Disadvantages:**
* It does not support custom domains. Your services are exposed using URL: https://{fabric-name}.{azure-region}.cloudapp.azure.com:19008/{Application}/{Service}
* After deploying a sample asp.net application, I found it fails with loading static content like JavaScript and CSS because the URLs are missing the “{Application}/{Service}” part.

## Azure Application Service
**Advantages:**
* Easy configuration of custom domains and SSL certificates
* It supports client certificates
* It supports Staging and Deployment slots, Upgrade domains.
* You can trigger deployment with a Git commit
* You can deploy from Visual Studio (WebDeploy)
* Custom domains

**Disadvantages:**
* It does not host Console Applications, you can workaround using Web Jobs
* Your app does not own the file system. There are paths missing or forbidden
* Your app does not own the certificate store. There are areas forbidden
* No registry keys management

## Azure Container Service
Not evaluated yet as it only runs on Linux