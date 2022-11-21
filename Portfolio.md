#Portfolio


## 1. Web Application
**Learning outcome:**

You design and build **user-friendly, full-stack** web applications.

**Clarification**

**User-friendly:** You apply best practices when creating user interfaces and basic user experience testing and development techniques.

**Full-stack:** You design and build a full stack application using a commonly accepted front end Javascript framework and back end application implementing relevant communication protocols, persistence of data by usage of ORM and addressing asynchronous communication issues.

For my project I have designed and build a full stack application with the following technologies: 
1. React
2. Java Spring-Boot
3. Micro-Services

For more explanation please go to this **wiki-page:**
https://github.com/Davidchang24/Chessworkz/wiki/Architectual-and-Technical-Choices

## 2. Software Quality 
**Learning outcome:**

You use software tooling and methodology that continuously monitors and improve the software quality during software development.

**Clarification:**

Tooling and methodology: Carry out, monitor and report on unit integration, regression and system tests, with attention for security and performance aspects, as well as applying static code analysis and code reviews.
For my project I have automated the tests with the help of CI/CD. I've also implemented static code analysis with Sonarcloud.

**Automated tests:**
![](../../../../var/folders/0h/35bz5p292j37js8tkrcfp09m0000gn/T/TemporaryItems/NSIRD_screencaptureui_I6bxCe/Screenshot 2022-11-21 at 10.29.11.png)

**Static code analysis:**
![](../../../../var/folders/0h/35bz5p292j37js8tkrcfp09m0000gn/T/TemporaryItems/NSIRD_screencaptureui_RpLRJF/Screenshot 2022-11-21 at 10.04.03.png)
## 3. Agile Method
**Learning outcome**

You choose and implement the most suitable agile software development method for your software project.

**Clarification:**

**Choose:** You are aware of the most popular agile methods and their underlying agile principles. Your choice of a method is motivated and based on well-defined selection criteria and context analyses.

For my project I've chosen to work with scrum.
For my research on Agile please take a look at: https://docs.google.com/document/d/181k6UuPZvZHejN7a3OOjGnuR6QwEX-0F3L9M_SmxGec/edit?usp=share_link

## 4. CI/CD
**Learning outcome:**

You design and implement a (semi)automated software release process that matches the needs of the project context.

**Clarification:**

**Design and implement:** You design a release process and implement a continuous integration and deployment solution (using e.g. Gitlab CI and Docker).

For my project I have implemented a CI/CD pipeline with GitHub CI, Docker and Heroku.
![](../../../../var/folders/0h/35bz5p292j37js8tkrcfp09m0000gn/T/TemporaryItems/NSIRD_screencaptureui_Df4LJi/Screenshot 2022-11-21 at 10.08.01.png)

I have 2 main branches that I work in. Dev branch, that holds the latest version that I worked on and Main branch, the latest stable version that should be live. 

The workflow that I had in mind goes like this: 
1. **Push to dev branch**.
2. Java-pipeline with maven (runs tests and builds the project). ![](../../../../var/folders/0h/35bz5p292j37js8tkrcfp09m0000gn/T/TemporaryItems/NSIRD_screencaptureui_Yt3IPn/Screenshot 2022-11-21 at 10.22.03.png)
3. Code quality scan (static code analysis) ![](../../Desktop/Screenshot 2022-11-21 at 10.22.28.png) https://sonarcloud.io/project/overview?id=Davidchang24_Chessworkz
4. Send **Merge request** to main branch if it passed the first 2 steps. 
5. Build and push docker image.![](../../../../var/folders/0h/35bz5p292j37js8tkrcfp09m0000gn/T/TemporaryItems/NSIRD_screencaptureui_Dx5LQL/Screenshot 2022-11-21 at 10.23.59.png)
6. Deploy to Heroku so it becomes the live version. ![](../../../../var/folders/0h/35bz5p292j37js8tkrcfp09m0000gn/T/TemporaryItems/NSIRD_screencaptureui_76BUsU/Screenshot 2022-11-21 at 10.24.18.png)

## 5. Cultural differences and ethics
**Learning outcome:**

You recognize and take into account cultural differences between project stakeholders and ethical aspects in software development.

**Clarifications:**

**Recognize:** Recognition is based on theoretically substantiated awareness of cultural differences and ethical aspects in software engineering.

**Take into account:** Adapt your communication, working, and behavior styles to reflect project stakeholders from different cultures;

Address one of the standard Programming Ethical Guidelines (e.g., ACM Code of Ethics and Professional Conduct) in your work.

## 6. Requirements and design
**Learning outcome:**

You analyze (non-functional) requirements, elaborate (architectural) designs and validate them using multiple types of test techniques.

**Clarification:**

**Multiple types of test techniques:** You apply user acceptance testing and stakeholder feedback to validate the quality of the requirements. You evaluate the quality of the design (e.g., by testing or prototyping) taking into account the formulated quality properties like security and performance.

The requirements are formulated in user-stories since I'm working in an agile (scrum) way. For the full list of user-stories please take a look at:
https://github.com/Davidchang24/Chessworkz/issues?q=is%3Aopen+is%3Aissue+label%3A%22user+story%22

For the design I've used the c4 Model it helped my contextualize my data needs. For more information please look at: 
https://github.com/Davidchang24/Chessworkz/wiki/Design

## 7. Business processes
   **Learning outcome:**

You analyze and describe simple business processes that are related to your project.

**Clarification:**

**Simple:** Involving stakeholders, predominantly sequential processes with one or two alternative paths.

**Related:** Business processes during which the software that you are developing will be used (business processes that the software must support by fully or partially automating them).

or

Business processes needed for the success of your software development project (e.g., product release, market release, financial assurance).

## 8. Professional
   **Learning outcome:**

You act in a professional manner during software development and learning.

**Clarification:**

**Professional manner:**

You develop software as a team effort according to a prescribed software methodology and following team agreements. You are able to track your work progress and communicate your progress with the team.

You actively ask and apply feedback from stakeholders and advise them on the most optimal technical and design (architectural) solutions.
You choose and substantiate solutions for a given problem.