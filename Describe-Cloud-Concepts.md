## Describe Cloud Computing

### What is cloud computing?
- Delivery of computing services over the internet
- Includes common infrastructure like VMs, storage, DBs & networking.
- Also expands traditional IT offerings to cover IoT, ML and AI (for example). 
- Is not constrained in the same way traditional datacentre ops are: What you pay for is the convenience of large, elastic scaling and abstracting the physical maintenance of hardware

### Describe the shared responsibility model
- Traditionally, corporate physical datacentre space is maintained by the company and they will ensure the security, maintain or replace the servers if needed, etc (in practice most corporate datacentres are rented from providers but only the physical space and security elements: They may also take care of replacing hardware at the request of the customer, or the customer themselves may be responsible for this either in person or in collaboration with the DVC owner
- It department is responsible for maintaining infrastructure and software (OS, networking kit, updating software, whatever)
- Shared responsibility abstracts the datacentre itself away from the company and means the provider takes care of physical security, power, cooling, network connectivity and so on (much like a traditional datacentre provider), but on a huge scale so you can request resources whenever you want
- Customer is responsible for data and information stored there, and the access security of it
- Responsibilities can change depending upon the situation: cloud SQL means your are responsible for the databases themselves, but the provider is responsible for the maintenance of the underlying SQL Server instances, hardware, patching etc, but if you use SQL installed on a VM, they you are responsible for the patching, updates, how the physical files are stored on the VM disks etc
- On-premise datacentres mean you are responsible for everything (on-premise doesn't always mean physical on-premise: You can rent dedicated space in a datacentre provider but that does not mean it is a cloud solution). Cloud computing can remove a number of responsibilities from users which means they can focus on the things that make a business rather than the day to day maintenance. However, the exact nature of cloud services can mutate the shared responsibilities one way or another:
  - Iaas means the consumer has most responsibility for the consumer since you are creating your own infrastructure within the cloud provider which will need maintenance (albeit underlying systems are still maintained by the provider as is physical security, power, connectivity). Think of a corporate network being hosted in a cloud provider along with the disk storage and all the rest that goes along with a normal corporate network, as well as possibly some software offerings, VMs etc.
  - SaaS involves the least consumer responsibility since you are mostly just deploying code to or consuming services that already exist as a commodity, such as Function Apps or Web Apps etc.
  - PaaS is a middle ground with responsibility more evenly shared between provider and consumer
- Consumers will *always* be responsible for:
  - The information and data stored in the cloud
  - Devices that are allowed to connect to your cloud
  - The accounts and identities of the people, services and devices within the organisation
- Cloud providers will *always* be responsible for:
  - The physical datacentre
  - The physical network
  - The physical hosts
- The chose service model will determine responsibility for things like:
  - Operating systems
  - Network controls
  - Applications
  - Identity and infrastructure


### 