
## TaskoMask Application Architecture
![onionarchitecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/onionarchitecture.png)

We follow Onion Architecture so generally we have following layers:
- Domain (Domain & Domain.Core)
- Infrastructure (Infrastructure.Data & Infrastructure.CrossCutting)
- Application (Application & Application.Core)
- Presentation (Web & Web.Admin & Web.Api & Web.Common)
- Tests (UnitTests.Base & Application.UnitTests)

### Domain Layer
In this layer we model our domain by DDD concepts. Mainly it contains Entities, Events and Repository Interfaces. 
In domain part of application architecture you see a layer named **Domain.Core**. This layer acts as seed work and we put all seed work items in it for example base models, enums, resources and so on. But it just contains items that domain need them so any other items must placed in another layer by their usage.

### Infrastructure Layer
Infrastructure part of application architecture divided into 2 layers just to keep things clean and relevant so we define **Infrastructure.Data** to hold all items about data configuration like database context, event store, repositories and we use **Infrastructure.CrossCutting** to implement any other cross cutting concern like bus, ioc, mapper and so on.

### Application Layer
In this layer we mainly implement application services and CQRS and handle any other things about use caces.
In application part of our application architecture you see a layer named **Application.Core**. This layer acts as seed work and we put all seed work items in it for example base classes, behaviors, resources and so on. But it just contains items that Application need them so any other items must placed in another layer by their usage.

### Presentation Layer
This is UI part of application architecture and contains some web project as explained below:

- [Web](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Web): This layer implemented by **Blazor** and it contains a website and a user panel for managing user's tasks. This layer uses REST API provided by TaskoMask.Web.Api and make an interactive web client.
- [Web.Admin](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Web.Admin): This layer implemented by ASP.NET MVC and it contains a panel to manage whole TaskoMask data by administrators.
- [Web.Api](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Web.Api): This layer implemented by ASP.NET Web API and it contains REST API services for TaskoMask clients.
- [Web.Common](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Web.Common): This layer is to share items between all presentation layers. like base controllers, authentication services, components and so on

### Tests Layer
It contains all unit and UI tests for the application. We focus on unit test but try to add some UI tests to be use as a tutorial.


## Pipelines
### Command Request Pipeline
![cmd pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/cmd-req-pipeline-0.jpg)
### Query Request Pipeline
![query pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/query-req-pipeline-0.jpg)

## Attention
This is an open source project an some times it can have some differences between docs and the source so if you had a problem please tell us in issues or feel free to fix it by a pull request
