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
4. Cypress
5. Azure
6. Docker

For more explanation please go to this **wiki-page:**
https://github.com/Davidchang24/Chessworkz/wiki/Architectual-and-Technical-Choices

## 2. Software Quality 
**Learning outcome:**

You use software tooling and methodology that continuously monitors and improve the software quality during software development.

**Clarification:**

Tooling and methodology: Carry out, monitor and report on unit integration, regression and system tests, with attention for security and performance aspects, as well as applying static code analysis and code reviews.

For my project I have automated the tests with the help of Github actions. I've also implemented static code analysis with Sonarcloud.

I used Github Actions (see CI/CD) combined with automated testing and code analysis to continuously improve and monitor the quality of my code. I've also used code review to check each pull request before allow it through.
**Automated tests:**
<img width="1273" alt="Screenshot 2022-11-21 at 12 55 58" src="https://user-images.githubusercontent.com/57895305/203046521-1a2f473d-25b2-4cb0-86bc-43fa5d870df7.png">
Example of an integration test in one of my services
![img_7.png](Images/img_7.png)
**Static code analysis:**
![image](https://user-images.githubusercontent.com/57895305/212640206-6482b398-15e4-4407-9634-951b0abf4047.png)


I've also added front-end testing with Cypress. Cypress is a fast, easy and reliable testing tool for anything that runs in a browser.
The way the code is written in a sort of story, which is easy to understand.

 
<img width="1450" alt="Screenshot 2023-01-16 at 10 04 32" src="https://user-images.githubusercontent.com/57895305/212639056-87fe477e-3b23-4cd7-82b0-62d674218208.png">


## 3. Agile Method
**Learning outcome**

You choose and implement the most suitable agile software development method for your software project.

**Clarification:**

**Choose:** You are aware of the most popular agile methods and their underlying agile principles. Your choice of a method is motivated and based on well-defined selection criteria and context analyses.

During the group project we've been working in an agile way. As a group we've chosen to use Scrum. This is what we're most familiar with and the PO's also seemed to have experience with.
We worked in sprints of 3 weeks, during these sprints we work on user-stories that we've prioritised with the PO's. 
![img_8.png](Images/img_8.png)

These **user-stories** are given **story points** (grade for difficulty judged by all group members). We use these story points to track our work speed (how many points can we clear in a sprint?).
<img width="957" alt="Screenshot 2022-12-15 at 14 39 30" src="https://user-images.githubusercontent.com/57895305/207873325-ae3a60cd-1d15-46a0-8225-bb409da528a3.png">


![image](https://user-images.githubusercontent.com/57895305/207856603-84902e73-8c48-465a-90e8-7bfce2d45008.png)

The idea is that we work on these user-stories in each sprint, test (acceptance criteria) and deploy it and then review it with our PO's.
It's a continues cycle that keeps repeating until we finish all the user-stories. After each sprint we try to refine  our user-stories and do retrospectives with the team. This way we try to improve each time we start a new sprint.

The method we used during the retrospectives is that each of our team members try to notate 3 things we did great at and also 3 points where we could improve on. We try to make action points and focus on these the next sprint. 

Example: <img width="974" alt="Screenshot 2022-12-15 at 14 40 26" src="https://user-images.githubusercontent.com/57895305/207873539-01bf3482-cc71-4205-b13c-f7696a53b7c8.png">


Reflection: 

I felt that as a group we were proficient in the technical part of the project, this includes coding, designing, etc.
But organising wasn't our strongest attribute. This caused some slight inconveniences when we tried to reflect on a sprint. 

Some felt that the productivity was differing quite a lot in the group. 
This I think, was mainly because of the lesser attention to detail that was put into Scrum method such as the stand-ups, refinement and the creation of tickets.
The great results we had during our spring deliveries overshadowed this problem for quite some time. 

Only until we truly became critical in our way of working (after sprint 3 retrospective) that we achieved a new level of productivity.
This showed me how important it is to have well-prepared and useful stand-ups/ planning-board and of course applying the feedback during retrospectives. I noticed that we weren't as often asking the questions
'What can I do now?', 'What are you doing right now?' and 'How far along are you with the part that you were busy with?'.

I've learned a lot during this project about why Agile working is and why it's used. I've experienced managing it as a scrum master myself and felt the improvement that it can provide when used the correct way in practice.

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
![img_4.png](Images/img_4.png)
![img_5.png](Images/img_5.png)

Each userstory has acceptance criteria that is explained in detail.
![img_6.png](Images/img_6.png)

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

Recognising and taking into account cultural differences between project stakeholders is important in software development as it can have a significant impact on the success of the project. Cultural differences can affect communication, expectations, and decision-making, and failing to acknowledge them can lead to misunderstandings and conflicts.

To address cultural differences, it's essential to establish open and clear communication channels, encourage active listening, and foster mutual respect and understanding among team members. It may also be helpful to have a diverse team, with members from different cultural backgrounds, to bring different perspectives to the project.

In terms of ethical aspects, software development raises many ethical questions, such as data privacy, data security, and user autonomy. It's essential to consider the potential impact of the software on users and society and to ensure that it aligns with ethical principles. This can be achieved by incorporating ethical considerations into the development process, such as conducting risk assessments, performing user testing, and seeking feedback from stakeholders. Additionally, it's important to ensure that the software does not discriminate or perpetuate any biases, and to be transparent about the data collection and usage.

In summary, recognising and taking into account cultural differences between project stakeholders, and considering ethical aspects in software development is crucial for the success of a project and to ensure that the software aligns with ethical principles.

#### Reflection:
All my group project members were native dutch, this also includes the PO's and even the teacher of GP. 
In terms of cultural differences within the group we had people from different provinces, but I felt that we didn't have difficulties getting along with each other.
The members in my group were very self critical, hardworking and clear in communication. From previous project I didn't experience this level of reflection/critical feedback, but I learned through the sprints that this was out of best interest for the group and individual. It helped us improve continuously with each sprint.

All of our code and documentation is written in English to take into account that non native speakers might work on this project.

I can conclude that the processes within the group went smoothly. 
What I did struggle with was the PO's accent. They were also from different province with thick accents. We tried to take into account that they obviously can't change how they speak. So we found a solution to use louder speakers when having a meeting online and listen carefully during presentation in person.

Finally I learned quite a bit from a group member leaving in the middle of the semester without notice. We handled the process with care, tried to contact him, not to draw any conclusions when he didn't show up. Instead we approached our teacher and semester coach to handle the situation. 

## 6. Requirements and design
**Learning outcome:**

You analyse (non-functional) requirements, elaborate (architectural) designs and validate them using multiple types of test techniques.

**Clarification:**

**Multiple types of test techniques:** You apply user acceptance testing and stakeholder feedback to validate the quality of the requirements. You evaluate the quality of the design (e.g., by testing or prototyping) taking into account the formulated quality properties like security and performance.

At the start of the semester we got a list of milestones for the project that was available from our PO's. 
The project can be described as a web application that helps restaurants automate and manage ordering food.

Out of those milestones we made a list of requirements, since we're working in an agile way. 

![img_9.png](Images/img_9.png)

As you can see, all the user-stories have been given story-point. 
In the first sprint we were using T-Shirt sizes to categorize our priorities of user-stories.
We got feedback from the PO's and teacher that it would become too restricting. 

For example: What happens when more user-stories become larger and the biggest size you have is XL? Do you keep downscaling the others? Or are you going to use XXL, XXXL?

Our answer wasn't that clear. We came to the conclusion that the use of story-points was necessary. 


They've also been assigned with Acceptance criteria:
![img_10.png](Images/img_10.png)

Acceptance criteria help us define what should be done for a user-story in specific, but also controls the quality that is delivered.

But the most important quality control happens at the sprint delivery with our PO's. 
In each delivery we show what we've accomplished until then and what was promised. 
Technical decisions that have been made are explained in detail to the PO's, so that they can have their input and approval of our choices.

Example of how a delivery would look in the form of a presentation: 

![img_11.png](Images/img_11.png)

![img_12.png](Images/img_12.png)

![img_13.png](Images/img_13.png)

Example of feedback that has been notated:

![img_14.png](Images/img_14.png)

Reflection:
I felt that as a group we performed quite well on the topic of requirements and design. The PO's delivered the 'milestones' that they had in mind quickly and clearly. 
This made our job quite a bit easier. We got the initial list of requirements down in the first week and validated them with the PO's during our delivery. They gave us some tips such as 
acceptance criteria and splitting up bigger user-stories into smaller ones.

Also, at every sprint delivery we explain our choices made, for example the use of certain technologies, design of the website, etc. to the PO's and asked for their opinion.
Their feedback was mostly positive as I've experienced it, this shows again that our group was quite strong in the technical part of the project. They mostly had minor tips about the design of the website. 

Before the project I had worked with scrum on multiple occasions, I already had some idea's about requirements and design. 
What I've learned during this project are the fine details needed to write requirements well, such as story-points, Acceptance criteria and refinement.


## 7. Business processes
   **Learning outcome:**

You analyse and describe simple business processes that are related to your project.

**Clarification:**

**Simple:** Involving stakeholders, predominantly sequential processes with one or two alternative paths.

**Related:** Business processes during which the software that you are developing will be used (business processes that the software must support by fully or partially automating them).

or

Business processes needed for the success of your software development project (e.g., product release, market release, financial assurance).

I have made a business process model that shows the flow of our group project application:
![BPMN Groepsproject](https://user-images.githubusercontent.com/57895305/212052203-1a2e0c95-b8ef-472a-b6a0-7a4f58353e0e.png)


## 8. Professional
   **Learning outcome:**

You act in a professional manner during software development and learning.

**Clarification:**

**Professional manner:**

You develop software as a team effort according to a prescribed software methodology and following team agreements. You are able to track your work progress and communicate your progress with the team.

You actively ask and apply feedback from stakeholders and advise them on the most optimal technical and design (architectural) solutions.
You choose and substantiate solutions for a given problem.

During the group project we worked with a team of 6 people. At the start of the semester we agreed upon terms that would allow us to work in a professional environment. We had rules that were clearly stated such as time that you should be available, actions when you don't show up during work days, etc.

We used stand-ups every morning when we worked on the project. So that we could track the progression of the team and each individual.

### Research:
I've written two researches to compliment my individual project. 

Please see researches:

1. [Integration Testing research](https://github.com/Davidchang24/Chessworkz/wiki/Integration-testing-research)
2. [SQLi Research](https://github.com/Davidchang24/Chessworkz/wiki/SQLi-Research)