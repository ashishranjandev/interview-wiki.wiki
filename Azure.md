### Two way to pay

* Pay as you go
* Passcode

### Resource Group

Like a room is hotel.
How I am paying? - Using Subscription.

All services in a resource group share same lifecycle. Grouping services in a project.

## App Services

* Shared Infra
* We can change app service plan later

How to deploy Code?
Deployment -> Deployment Center -> Source

#### App Service Plans
* Basic
* Production
* Isolated [Will Require App Service Environment]

#### Adding Identity Providers

#### Scaling Out
* Auto Scale - We can still add a maximum value. We should keep a minimum value as 1 as well for availability. 
We can add rules and scaling conditions
* Fixed Instance Count

#### Networking

* Inbound = IP the load balancer connects to for customer usage
* Outbound = network ips the app could use to connect to other Azure services

#### Virtual Network - Isolated Virtual Network
#### Hybrid Connection - Isolated Virtual Network

The outbound IP address of Azure app service might change, see [when it will change](https://docs.microsoft.com/en-us/azure/app-service/overview-inbound-outbound-ips#when-outbound-ips-change).

So you could have two options:

* [Hybrid connection](https://docs.microsoft.com/en-us/azure/app-service/app-service-hybrid-connections). It makes outbound calls to Azure over port 443. Hybrid Connections provides access from your app to a TCP endpoint and does not enable a new way to access your app. As used in App Service, each Hybrid Connection correlates to a single TCP host and port combination.
* [VNet integration](https://docs.microsoft.com/en-us/azure/app-service/web-sites-integrate-with-vnet) and VPN gateway. With these methods, you can access the RabbitMQ service in a private network with a point to site or site to site VPN connection. VNet Integration is used only to make outbound calls from your app into your VNet. It doesn't grant inbound private access to your app from the VNet. In this case, If you want to [use Private Endpoints for Azure Web App](https://docs.microsoft.com/en-us/azure/app-service/networking/private-endpoint), then you need to either integrate with Azure DNS Private Zones or manage the private endpoint in the DNS server used by your app.


## Functions

Functions 

* Execution should not take **more than 15 mins**.
* Storage Account is needed (Backup + Logs)

Function app - Only functions that needs a trigger to go in a Function app.

Plans 

* App Service Plan - same as App Service
* Consumption - Servless
* Functions - Premium [Vnet + Unlimited duration of Execution]

In Function app -> When we try to create a function it asks for a trigger.
It creates 3 files
* run.css - functions code
* readMe - Documentation
* functions.json - Properties

### Durable Functions Orchestration[They can call each other.] - What about functions using more than 15 mins? 

Types: [Cloud will ask for the type]

* Orchestrator
* Activity
* Entity - Retrieving records, allowing customer to change the record, saving the updated record - Output will not change
* Client - 

Class is Created -> Has 3 functions -> HttpStart -> Runorchestrator -> [Activity function]


## Storage Account

It can have

* Table
* File Share
* Queue
* Containers - most flexible - We can store whatever we want - Massively Scalable - Highly Secured - Highly Available (Always backed up)

Benefits of Containers
- most flexible 
- We can store whatever we want 
- Massively Scalable 
- Highly Secured 
- Highly Available (Always backed up)

BLOB - Binary large objects stored inside container - File, Media, Disk

When we say we need a blob storage account - we are going to create Container 

Region:
We don't create standalone storage account?
We are going to connect it to some other service - Function app, Logic Apps (Keep them in same region so that the performance is good)

Performance [To have file sharing]:

* Premium for High Transactions - Low Storage latency
File Sharing is available - 2 protocols
SMB - Server Messaging - Windows
NFS - Network file sharing - Linux

Redundancy Options:

Hardware Failure
Disaster
Power Failure

<img width="949" alt="image" src="https://user-images.githubusercontent.com/7961679/189839891-ad91c3b3-c4d5-4fbf-b59c-a0f45a918d24.png">


Questions to ask to select redundancy options

Do I need to have a secondary region to support me? Is the region I chose is not a stable one ?

No 2 options-> LRS & ZRS 

LRS Locally redundant storage account -> Cheapest One -> 
ZRS Zone Redundant Storage account -> High Availability -> Expensive than LRS -> Different Data centres have copies synchronously

Yes 2 Options -> GRS & GR
GRS Geo Redundant Storage Accounts -> Locally Copied Synchronously inn One DC -> Files Copied in One DC in another region Asynchronously 
GZRS Geo Redundant -> Files Copied in different data centres -> Files Copied in different regions in another region Asynchronously 

5th Option

Read Access on 2nd Region -> Trust that another copy is present


Encryption: 

Everything is encrypted. -> We can let MS use its key or we can provide our own key.
By default everything is encrypted.

Default Container is created. [$logs -> Everything happening inside the storage account.]


* Only users registered in my Active Directory.
* Blob - Only having connection strings -> will have read access
* User can have access to container setting and read access to the blobs

Blob types while uploading

* Block[Default] -> 190.7 PB -> Saved as Blocks for good scalability
* Append -> To add data to a block -> No Access Tier -> Can't be accessed directly
* Page 8 TB -> 

Access Tiers:

* Hot -> Block is frequently accessed -> Less money for read -> More money for storage
* Cool -> Block is moderately accessed -> More money for read -> Less money for storage
* Archive -> Very less money for Storage -> Very High Money for Reading

Moving from Hot to Cool is best Option
Not recommended to move from Archive(Dusty library) to Cool to High -> Goes to ReHydration -> Copy to Hot -> Takes hours

### Locking a file -> Acquire Lease

No one is allowed to modify/delete the file.

### SAS

Account Key is for access at Storage account level
and
SAS is for access at container level

To have same policy for all the SAS -> We can create Access Policy
