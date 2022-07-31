
## TaskoMask Application Architecture
![onionarchitecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/onionarchitecture.png)

We follow Onion Architecture, so generally we have the following layers:
- [Domain](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Libraries/3-Domain) (Domain.DomainModel & Domain.DataModel & Domain.Core & Domain.Share)
- [Infrastructure](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Libraries/1-Infrastructure) (Infrastructure.CrossCutting & Infrastructure.Data)
- [Application](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Libraries/2-Application) (Application & Application.Core & Application.Share)
- [Presentation](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation) (Website & AdminPanel & UserPanel & UserPanelAPI & Framework.Web & Framework.Share)
- [Tests](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Tests) (Unit & Integration & Acceptance)

### Domain
This layer contains **Domain.DomainModel** (by DDD concepts) and **Domain.DataModel**. Mainly it contains Entities, Events and Repository Interfaces. 
In domain part of application architecture, you see a layer named **Domain.Core**. This layer acts as seed work, and we put all seed work items in it, for example base models, Extensions and so on. But it just contains items that domain need them, so any other items must place in another layer by their usage.
There is another class library named **Domain.Share**. Actually, it is a part of Domain.Core, but it can be shared to different target frameworks. Especially in this application, it is used by Blazor project for implementing user panel. We use Share Layers because we don't want to add extra dependencies in some target projects.

### Infrastructure
Infrastructure part of application architecture divided into 2 layers just to keep things clean and relevant, so we define **Infrastructure.Data** to hold all items about data configuration like database context, event store, repositories.
Infrastructure.Data contains 4 layers :
- **Infrastructure.Data.Core** : It holds some common classes and configs for data.
- **Infrastructure.Data.Read** : It holds the configs and implementation for Read Side Database.
- **Infrastructure.Data.Write** : It holds the configs and implementation for Write Side Database.
- **Infrastructure.Data.Generator** : This layer exists to generate some sample data to be used in integration tests or admin panel demo.


Also we use **Infrastructure.CrossCutting** to implement any other cross-cutting concern like bus, ioc, mapper and so on.

### Application
In this layer we mainly implement application services and CQRS and handle any other things about use cases.
In application part of our application architecture you see a layer named **Application.Core**. This layer acts as seed work, and we put all seed work items in it for example base classes, behaviors, resources and so on. But it just contains items that Application need them, so any other items must placed in another layer by their usage.
There is **Application.Share** that works like Domain.Share.

### Presentation
This is Presentation part of application architecture and contains some web project and framework class library as explained below:

- [Website](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/3-UI/Website): This layer implemented by **ASP.NET Core MVC** and it contains a landing page website for TaskoMask.
- [UserPanel](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/3-UI/UserPanel): This layer implemented by **Blazor WebAssembly** and it contains a dashboard panel to be used by end users for managing their tasks.
- [AdminPanel](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/3-UI/AdminPanel): This layer implemented by **ASP.NET Core MVC** and it contains a panel to manage whole TaskoMask data by administrators.
- [UserPanelAPI](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/2-API/UserPanelAPI): This layer implemented by **ASP.NET Core Web API** and it contains REST API services for TaskoMask UserPanel.
- [Framework.Web](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/1-Framework/Framework.Web): This layer is to share items between all presentation layers. Like base controllers, authentication services, components and so on
- [Framework.Share](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/1-Framework/Framework.Share): This works like Domain.Share.

### Tests
It contains all Unit & Integration & Acceptance tests for the application.


## Pipelines
### Command Request Pipeline
![cmd pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/cmd-req-pipeline-0.jpg)
### Query Request Pipeline
![query pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/query-req-pipeline-0.jpg)

## Attention
This is an open source project, and sometimes it can have some differences between docs and the source so if you had a problem please tell us in issues or feel free to fix it by a pull request
