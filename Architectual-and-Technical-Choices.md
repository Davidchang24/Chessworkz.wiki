### This file contains the Architectural and Technical choices for the Chessworkz project.

It includes the following topics:

- Architectural
  - Front-end framework
  - Back-end 
  - Microservices
  - Spring boot
  - Docker
  - Cypress
  - Azure
 
- Technical
## Architectural
### Front-end framework
For the front-end I will use a javascript framework. I have chosen React, why? It promises a fast learning curve and good performance, because it uses a virtual dom. It is also very well documented and maintained.

### Back-end
In the previous semesters I've used C# as the main language. This semester we had the choice to expand on that knowledge in 2 different ways. Dive deeper into C# or try something new. I've chosen for the ladder and gone with Java. The syntax sightly differs from C#, but it's also an OOP so picking it up shouldn't be too difficult.

### Microservices
To creating something that is called a distributed system, we need to build multiple small systems that have their own responsibility (that can run separately from each-other). The microservice architecture holds that philosophy "Do one thing and do it well". In other words builds small, independent and self-contained services that are ready to go.

### Spring boot
![image](https://user-images.githubusercontent.com/57895305/212643771-24e1552c-8a75-4da5-b85c-e12279948c8f.png)
"Spring Boot helps developers build applications with ease and with far less toil than other competing paradigms. Embedded web servers, auto-configuration, and “fat jars” help you get started quickly, and innovations like LiveReload in Spring DevTools mean developers can iterate faster than ever before."
Spring boot is a framework in java that provides developers a auto configurable production-grade spring application that you can "just run". 
It is well documented and the most popular framework.



### Docker
![image](https://user-images.githubusercontent.com/57895305/212643699-66228e11-c335-417d-8e0a-afc32aa97901.png)

To provide the CD part in my project I've chosen to use Docker. Docker provides fast deployment and ease of creating new instances. It allows me to ship everything that I need to run my application with in a container. 


### Azure
![image](https://user-images.githubusercontent.com/57895305/212643836-be903e2a-e93f-4d7e-a46a-2325f7c23bd3.png)
Azure is my choice for the deployment part of my project. Our school provides credits for azure, which makes it basically free. 
Azure also allows me to use docker containers to deploy my applications.
Other platforms that I've looked at are for example Heroku. 
Heroku provides easy and fast deployment with their Dyno's, but sadly the free tier expired in 2022.

