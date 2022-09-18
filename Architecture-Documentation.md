
In the past ([until this last commit](https://github.com/hamed-shirbandi/TaskoMask/tree/af7f7418c7811ecf2db3bb9324bd070e37eb7a82)) we used a **Monolithic** Architecture and inside it, we used Clean Architecture for development. After a while, when the app was in a stable state, we decide to migrate the Architecture from Monolith to **Microservices** by following [Strangler application pattern](https://microservices.io/refactoring/).
According to the Microservices architecture, we extract some services by using aggregate and BC concepts of DDD and develop them separately using Clean Architecture.

## TaskoMask Development Architecture
At the first step of refactoring the architecture from Monolithic into Microservices, we prepared the development architecture like below diagram and then considered the monolith as a single service, so we were able to extract each services step by step.

🔴Attention: We decided to separate each services into Read and Write parts. It helps us to keep the things more clean and maintainable and easy to change. Also, we can decide how to scale a service in production by considering the loads on its Read and Write side.

> You can browse the code related to the first step from [this commit](https://github.com/hamed-shirbandi/TaskoMask/tree/6f1fec384f1e87d3aba4d1d98f877b5613626c27).


![development architecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/development-architecture-v1.jpg)

## TaskoMask Deployment Architecture
After extracting all services and making communication between them and implementing API Gateways, observability, monitoring, etc. the architecture is like following diagram:


![development architecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/deployment-architecture-v1.jpg)


## Developing services using Clean Architecture
As you see in the TaskoMask development architecture diagram, each service is developed over Clean Architecture like following diagram:

![Clean-Architecture](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/Clean-Architecture.png)

So generally we have the following layers in each service:
- Domain
- Infrastructure
- Application
- API
- Tests

### Domain
This layer contains the domain model for the services, we use Rich domain model following DDD concepts for the Write side and Anemic domain model to be used in the Read side.

### Infrastructure
Here we config all infrastructure stuff like Database and other cross-cutting concerns like object mapper, mediator, etc. Also, general configuration come from building blocks like message bus, logging, etc.


### Application
In this layer we mainly implement use cases. We use the benefits of Use Case Driven Development approach and vertical slice architecture. If you are not familiar with these approaches, we recommend you to have a look on following posts:
- [Vertical Slice Architecture](https://jimmybogard.com/vertical-slice-architecture/)
- [Feature Folder Structure](http://www.kamilgrzybek.com/design/feature-folders/)
- [Use Case Driven Development by Valentina Cupać](https://www.youtube.com/watch?v=IZWLnn2fNko)

### API
This is the Presentation part of the services and contains a web API project. These API services are not accessible directly from the outside world and just can be used through API Gateways.

### Tests
It contains all Unit & Integration for the service.

<!--
## Command Request Pipeline
![cmd pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/cmd-req-pipeline.jpg)

## Query Request Pipeline
![query pipeline](https://github.com/hamed-shirbandi/TaskoMask/blob/master/docs/images/Architecture/query-req-pipeline.jpg)
-->