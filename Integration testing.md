## What is integration testing?

Integration testing (also called integration and testing or I&T) is the phase in software testing in which individual software modules are tested and tested as a group.
A software project often consists of multiple software modules, coded by different programmers.
Integration testing is conducted to evaluate the compliance of a system component with specified functional requirements. It occurs after unit testing and before system testing.
![img.png](img.png)

## Why would you do integration testing?

Although we test each module on an individual level, defects still occur for various reasons.
Examples are
1. A Module is made by an individual developer whose understand and programming logic may differ from others. Integration testing becomes necessary to verify that the software modules work in unity.
2. Interfaces of software modules with the databases could be wrong
3. Poor exception handling could cause issues.

## Example of integration testing

Integration tests differ from other tests cases in the sense that it focuses mainly on the flow of data/information between modules. The priority lies on linking the modules rather than unit functions (that should already be tested with unit tests). 

## What types of integration testing are there?

Here's a list of different strategies and the way they are executed and their limitation and advantages.

###Big bang testing:
Big bang testing is an I&T approach in which all the components or modules are integrated all at once and then tested.
With this method comes the prerequisite that all the components in the unit are completed.

####Advantages: 
1. Convenient when you have a small system.

####Disadvantages: 
1. Fault localization is more difficult because of the sheer amount of components tested
2. Links could be missed because of the sheer amount of components that need to be tested.
3. Since all modules are tested at once, high-risk modules are not isolated and tested on priority.

###Incremental testing:
In the Incremental Testing approach, 
testing is done by integrating two or more modules that are logically related to each other and then tested for proper functioning of the application. 
Then the other related modules are integrated incrementally and the process continues until all the logically related modules are integrated and tested successfully.

Incremental testing is carried out by two different methods:
1. Bottom up 
2. Top down

####Stubs and Drivers:
Stubs and drivers are the dummy programs in integration testing. These programs act as a substitution for the missing models in the testing.
They do not implement the entire programming logic of the module, but they simulate data communication between modules. 

####Stub: 
Is called by the Module under Test.

####Driver: 
Calls the Module to be tested.

###Bottom-up testing:

Bottom-up integration testing is a strategy in which the lower level modules are tested first. These tested modules are then further used to facilitate the testing of higher level modules.
The process continues until all modules at top level are tested. once the lower level modules are tested and integrated, then the next level of modules are formed.

Example:
![img_1.png](img_1.png)

Advantages:

1. Fault localization is easier.
2. No time  is wasted waiting for all modules to be developed unlike Big-bang approach

Disadvantages:

1. Critical modules (at the top level of software architecture) which control the flow of application are tested last and may be prone to defects.
2. An early prototype is not possible

###Top-down integration testing:
Top-down integration testing is a strategy which the higher modules are tested first and then lower level modules are tested and integrated in order to check the software functionality. Stubs are used for testing if some modules are not ready.

Example:
![img_2.png](img_2.png)

Advantages:
1. Fault localization is easier.
2. Possibility to obtain an early prototype.
3. Critical Modules are tested on priority; major design flaws could be found and fixed first.

Disadvantages:
1. Needs many stubs.
2. Modules at a lower level are tested inadequately.

###Sandwich Testing
Sandwich Testing is a strategy in which top level modules are tested with lower level modules at the same time lower modules are integrated with top modules and tested as a system. It is a combination of Top-down and Bottom-up approaches therefore it is called Hybrid Integration Testing. It makes use of both stubs as well as drivers.

![img_3.png](img_3.png)

###How to do Integration Testing?
The Integration test procedure irrespective of the Software testing strategies (discussed above):

Prepare the Integration Tests Plan
Design the Test Scenarios, Cases, and Scripts.
Executing the test Cases followed by reporting the defects.
Tracking & re-testing the defects.
Steps 3 and 4 are repeated until the completion of Integration is successful.

###Brief Description of Integration Test Plans
It includes the following attributes:

Methods/Approaches to testing (as discussed above).
Scopes and Out of Scopes Items of Integration Testing.
Roles and Responsibilities.
Pre-requisites for Integration testing.
Testing environment.
Risk and Mitigation Plans.

## How to do integration testing