
![development architecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/development-architecture.jpg)

In the past ([until this last commit](https://github.com/hamed-shirbandi/TaskoMask/tree/af7f7418c7811ecf2db3bb9324bd070e37eb7a82)) we used a **Monolithic** Architecture and inside it, we used Onion Architecture for development. After a while, we decide to migrate the Architecture from Monolith to **Microservices** by following [Strangler application pattern](https://microservices.io/refactoring/).
According to the Microservices architecture, we extract some services by using aggregate and BC concepts of DDD and develop them separately using Onion Architecture.

## Microservices Architecture
Migrating to microservices is in progress, and we put its documentation here as soon as possible.


## Onion Architecture
![onionarchitecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/onionarchitecture.png)

For developing each service we use Onion Architecture, so generally we have the following layers in each service:
- [Domain](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/2-Services/Monolith/Libraries/Domain) (Domain.DomainModel & Domain.DataModel)
- [Infrastructure](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/2-Services/Monolith/Libraries/Infrastructure) (Infrastructure.CrossCutting & Infrastructure.Data)
- [Application](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/2-Services/Monolith/Libraries/Application) (Application & Application.Core)
- [API](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/2-Services/Monolith/Api)
- [Tests](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/2-Services/Monolith/Tests) (Unit & Integration & Acceptance)

### Domain
This layer contains **Domain.DomainModel** (by DDD concepts) and **Domain.DataModel**. Mainly it contains Entities, Events and Repository Interfaces.

### Infrastructure
Infrastructure part of application architecture divided into 2 layers just to keep things clean and relevant, so we define **Infrastructure.Data** to hold all items about data configuration like database context, event store, repositories.
Infrastructure.Data contains 3 layers :
- **Infrastructure.Data.Read** : It holds the configs and implementation for Read Side Database.
- **Infrastructure.Data.Write** : It holds the configs and implementation for Write Side Database.
- **Infrastructure.Data.Generator** : This layer exists to generate some sample data to be used in integration tests or admin panel demo.


Also, we use **Infrastructure.CrossCutting** to implement any other cross-cutting concern like bus, ioc, mapper and so on.

### Application
In this layer we mainly implement application services and CQRS and handle any other things about use cases.
In application part of our application architecture, you see a layer named **Application.Core**. This layer acts as seed work, and we put all seed work items in it, for example base classes, behaviors, resources and so on. But it just contains items that Application need them, so any other items must place in another layer by their usage.

### API
This is the Presentation part of service architecture and contains some web API project.

### Tests
It contains all Unit & Integration for the service.


## Pipelines
### Command Request Pipeline
![cmd pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/cmd-req-pipeline.jpg)
### Query Request Pipeline
![query pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/query-req-pipeline.jpg)

## Attention
This is an open source project, and sometimes it can have some differences between docs and the source, so if you had a problem please tell us in issues or feel free to fix it by a pull request
