# Portfolio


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
For my project I have automated the tests with the help of Github actions. I've also implemented static code analysis with Sonarcloud.

**Automated tests:**
<img width="1273" alt="Screenshot 2022-11-21 at 12 55 58" src="https://user-images.githubusercontent.com/57895305/203046521-1a2f473d-25b2-4cb0-86bc-43fa5d870df7.png">
Example of an integration test in one of my services
![img_7.png](img_7.png)
**Static code analysis:**
<img width="1618" alt="Screenshot 2022-11-21 at 12 56 20" src="https://user-images.githubusercontent.com/57895305/203046649-f254d70b-d80e-4963-9067-da327eb3fd52.png">

## 3. Agile Method
**Learning outcome**

You choose and implement the most suitable agile software development method for your software project.

**Clarification:**

**Choose:** You are aware of the most popular agile methods and their underlying agile principles. Your choice of a method is motivated and based on well-defined selection criteria and context analyses.

During the group project we've been working in an agile way. As a group we've chosen to use Scrum. This is what we're most familiar with and the PO's also seemed to have experience with.
We worked in sprints of 3 weeks, during these sprints we work on user-stories that we've prioritised with the PO's. 
![img_8.png](img_8.png)

These **user-stories** are given **story points** (grade for difficulty judged by all group members). We use these story points to track our work speed (how many points can we clear in a sprint?).
<img width="957" alt="Screenshot 2022-12-15 at 14 39 30" src="https://user-images.githubusercontent.com/57895305/207873325-ae3a60cd-1d15-46a0-8225-bb409da528a3.png">


![image](https://user-images.githubusercontent.com/57895305/207856603-84902e73-8c48-465a-90e8-7bfce2d45008.png)

The idea is that we work on these user-stories in each sprint, test (acceptance criteria) and deploy it and then review it with our PO's.
It's a continues cycle that keeps repeating until we finish all the user-stories. After each sprint we try to refine  our user-stories and do retrospectives with the team. This way we try to improve each time we start a new sprint.

The method we used during the retrospectives is that each of our team members try to notate 3 things we did great at and also 3 points where we could improve on. We try to make action points and focus on these the next sprint. 

Example: <img width="974" alt="Screenshot 2022-12-15 at 14 40 26" src="https://user-images.githubusercontent.com/57895305/207873539-01bf3482-cc71-4205-b13c-f7696a53b7c8.png">


Reflection: 


## 4. CI/CD
**Learning outcome:**

You design and implement a (semi)automated software release process that matches the needs of the project context.

**Clarification:**

**Design and implement:** You design a release process and implement a continuous integration and deployment solution (using e.g. Gitlab CI and Docker).

For my project I have implemented a CI/CD pipeline with GitHub CI, Docker and Heroku.

<img width="289" alt="Screenshot 2022-11-21 at 12 57 08" src="https://user-images.githubusercontent.com/57895305/203046886-e9871536-75c4-416a-98b3-90a64cbd4d73.png">

I have 2 main branches that I work in. Dev branch, that holds the latest version that I worked on and Main branch, the latest stable version that should be live. 

The workflow that I had in mind goes like this: 
1. In my repository there is a project. In this project I have planned out the backlog with requirements.
![img_4.png](img_4.png)
![img_5.png](img_5.png)

Each userstory has acceptance criteria that is explained in detail.
![img_6.png](img_6.png)

Workflow of CI/CD
1. **Push to dev branch**.

2. Java-pipeline with maven (runs tests and builds the project). 
<img width="1152" alt="Screenshot 2022-11-21 at 12 58 17" src="https://user-images.githubusercontent.com/57895305/203047392-ae9ffe04-bcfb-4aee-8d92-c5f1813b8599.png">

3. Code quality scan (static code analysis)
<img width="634" alt="Screenshot 2022-11-21 at 12 59 23" src="https://user-images.githubusercontent.com/57895305/203047571-bd0fb072-2136-415e-89f2-3fdcaf04e6dc.png">

4. Send **Merge request** to main branch if it passed the first 2 steps. 
5. Build and push docker image.
<img width="638" alt="Screenshot 2022-11-21 at 13 00 21" src="https://user-images.githubusercontent.com/57895305/203047817-0679af9e-06f9-40d5-94da-ce7a14c84334.png">

6. Deploy to Heroku so it becomes the live version. 
<img width="442" alt="Screenshot 2022-11-21 at 13 00 48" src="https://user-images.githubusercontent.com/57895305/203047889-2858db4b-7449-456a-8a74-e1283ddf753c.png">

## 5. Cultural differences and ethics
**Learning outcome:**

You recognise and take into account cultural differences between project stakeholders and ethical aspects in software development.

**Clarifications:**

**Recognise:** Recognition is based on theoretically substantiated awareness of cultural differences and ethical aspects in software engineering.

**Take into account:** Adapt your communication, working, and behaviour styles to reflect project stakeholders from different cultures;

Address one of the standard Programming Ethical Guidelines (e.g., ACM Code of Ethics and Professional Conduct) in your work.

## 6. Requirements and design
**Learning outcome:**

You analyse (non-functional) requirements, elaborate (architectural) designs and validate them using multiple types of test techniques.

**Clarification:**

**Multiple types of test techniques:** You apply user acceptance testing and stakeholder feedback to validate the quality of the requirements. You evaluate the quality of the design (e.g., by testing or prototyping) taking into account the formulated quality properties like security and performance.

The requirements are formulated in user-stories since I'm working in an agile (scrum) way. For the full list of user-stories please take a look at:
https://github.com/Davidchang24/Chessworkz/issues?q=is%3Aopen+is%3Aissue+label%3A%22user+story%22

For the design I've used the c4 Model it helped my contexualize my data needs. For more information please look at: 
https://github.com/Davidchang24/Chessworkz/wiki/Design

## 7. Business processes
   **Learning outcome:**

You analyse and describe simple business processes that are related to your project.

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