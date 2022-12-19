# How to run with Docker Compose
Here, we have 3 options to make the environment ready and run TaskoMask components through a docker-compose file:


## 1- Run the environment Independently:
If you want to run or debug some components you need to first make the environment ready because they have some dependencies like MongoDB, Redis, etc. Just run the below commands from the [/src/6-Docker/](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/6-Docker) directory through CLI and then the environment is ready:

`...\src\6-Docker> docker-compose -f Infrastucture.yml up -d   ` 


## 2- Run components without debugging:
If you want to run all the components and their dependencies without needing to debug them, you can run the below commands from the [/src/6-Docker/](https://github.com/hamed-shirbandi/TaskoMask/tree/master/src/6-Docker) directory through CLI:

`...\src\6-Docker> docker-compose build `

`...\src\6-Docker> docker-compose up -d`

Then you should be able to browse different components of the application by using the below URLs :

> **Website**:  https://localhost:5009

> **Identity Provider**:  https://localhost:5017

> **User Panel**:  https://localhost:5011

> **API Gateway**:  https://localhost:5001

> **Seq Dashboard**:  https://localhost:5341


## 3- Run components with debugging through Visual Studio:
If you need to run and debug all the components in Visual Studio, then you can modify the [launchSettings](https://github.com/hamed-shirbandi/TaskoMask/blob/master/src/6-Docker/launchSettings.json) and set the desired services to StartDebugging in default profile named Docker Compose or add new custom profile. Then select docker-compose in the debug items and click on DockerCompose (profile name)

Read [related articles](https://docs.microsoft.com/en-us/visualstudio/containers/launch-profiles?view=vs-2022) on Microsoft.

***


# How to run with Kubernetes
The instructions will be added as soon as we prepare the configurations for it
