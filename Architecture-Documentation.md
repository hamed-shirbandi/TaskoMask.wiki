
## TaskoMask Application Architecture
![onionarchitecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/onionarchitecture.png)

We follow Onion Architecture so generally we have following layers:
- Domain (Domain & Domain.Core)
- Infrastructure (Infrastructure.Data & Infrastructure.CrossCutting)
- Application (Application & Application.Core)
- Presentation (Web & Web.Admin & Web.Api & Web.Common)
- Tests (UnitTests & UITests)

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

- **Web**: this is an Asp.net MVC project that contains a public site for TaskoMask and people can see a landing page to know about the site and can make an account by registration and use the features to manage their tasks. TaskoMask user dashboard exists in this layer and it contains all task managing features we prepared for members.
we developed the site by MVC as a client app just to show programmers how they can develope it but we made Rest api services to all of front-end and mobile developer how like to make own client app.

- **Web.Admin**: this is an Asp.net MVC project that contains administration dashboard just to use by TaskoMask owner. By this dashboard we can manage all members and all their activities.

- **Web.Api**: this is an Asp.net Web Api project that contains all our Rest api services. everyone can use it freely to make a custom client app. you can see [our api documentation](https://github.com/hamed-shirbandi/TaskoMask/wiki/Rest-Api-Documentation).

- **Web.Common**: This layer is to share items between all presentation layers. like base controllers, authentication services, components and so on

- **Tests**: This layer is to make unit and ui tests and it has some layers to test application and presentation layer.

## Pipelines
### Command Request Pipeline
![cmd pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/cmd-req-pipeline-0.jpg)
### Query Request Pipeline
![query pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/query-req-pipeline-0.jpg)

## Attention
This is an open source project an some times it can have some differences between docs and the source so if you had a problem please tell us in issues or feel free to fix it by a pull request
