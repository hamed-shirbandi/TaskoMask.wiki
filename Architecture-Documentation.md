
## TaskoMask Application Architecture
![onionarchitecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/onionarchitecture.png)

We follow Onion Architecture so generally we have following layers:
- [Domain](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Libraries/3-Domain) (Domain & Domain.Core & Domain.Share)
- [Infrastructure](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Libraries/1-Infrastructure) (Infrastructure.Data & Infrastructure.CrossCutting & Infrastructure.Share)
- [Application](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Libraries/2-Application) (Application & Application.Core & Application.Share)
- [Presentation](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation) (Website & AdminPanel & UserPanel & UserPanelAPI & Framework.Web & Framework.Share)
- [Tests](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Tests) (Unit & Integration & Acceptance)

### Domain Layer
This layer contains Read Model for the Read Side of application and Write Model implemented by DDD concepts. Mainly it contains Entities, Events and Repository Interfaces. 
In domain part of application architecture you see a layer named **Domain.Core**. This layer acts as seed work and we put all seed work items in it for example base models, Extensions and so on. But it just contains items that domain need them so any other items must placed in another layer by their usage.
There is another class library named **Domain.Share**. Actually it is a part of Domain.Core but it can be shared to different target frameworks. Especially in this application it is used by Blazor project for implementing user panel. We use Share Layers because we don't want to add extra dependencies in some target projects.

### Infrastructure Layer
Infrastructure part of application architecture divided into 2 layers just to keep things clean and relevant so we define **Infrastructure.Data** to hold all items about data configuration like database context, event store, repositories and we use **Infrastructure.CrossCutting** to implement any other cross cutting concern like bus, ioc, mapper and so on.
There is **Infrastructure.Share** too that works like Domain.Share.

### Application Layer
In this layer we mainly implement application services and CQRS and handle any other things about use caces.
In application part of our application architecture you see a layer named **Application.Core**. This layer acts as seed work and we put all seed work items in it for example base classes, behaviors, resources and so on. But it just contains items that Application need them so any other items must placed in another layer by their usage.
There is **Application.Share** too that works like Domain.Share.

### Presentation Layer
This is Presentation part of application architecture and contains some web project and framework class library as explained below:

- [Website](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/3-UI/Website): This layer implemented by **ASP.NET Core MVC** and it contains a landing page website for TaskoMask.
- [AdminPanel](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/3-UI/AdminPanel): This layer implemented by **ASP.NET Core MVC** and it contains a panel to manage whole TaskoMask data by administrators.
- [UserPanelAPI](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/2-API/UserPanelAPI): This layer implemented by **ASP.NET Core Web API** and it contains REST API services for TaskoMask UserPanel.
- [Framework.Web](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/1-Framework/Framework.Web): This layer is to share items between all presentation layers. like base controllers, authentication services, components and so on
- [Framework.Share](https://github.com/hamed-shirbandi/TaskoMask/tree/master/Src/Presentation/1-Framework/Framework.Share): This works like Domain.Share.

### Tests Layer
It contains all Unit & Integration & Acceptance tests for the application.


## Pipelines
### Command Request Pipeline
![cmd pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/cmd-req-pipeline-0.jpg)
### Query Request Pipeline
![query pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/query-req-pipeline-0.jpg)

## Attention
This is an open source project an some times it can have some differences between docs and the source so if you had a problem please tell us in issues or feel free to fix it by a pull request
