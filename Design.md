I’m going to use the c4 model, starting from c2 to conceptualise my needs on a higher to lower level. C2 can help me understand my data needs.
(Thinking about adding an external api that handles accounts, need to look further into this).
The application is built of 3 different tiers, the front-end is made with react, the back-end with Java spring boot and the database is MySQL. It is designed this way so that all the tiers are separately deployable and can be exchangeable.

## C2-Level
<img width="306" alt="Screenshot 2022-09-12 at 11 24 26" src="https://user-images.githubusercontent.com/57895305/189619185-819120f0-82f9-41d9-ba8c-5ae1a8dac2c5.png">

## C3-Level
For the C3 model we dive to a lower level, where we can logically describe the functionality of the application. We can group some of the functionality together when they have the same responsibility. For example, the requirements of having an account and to be able to log in can be grouped as the account component.

<img width="386" alt="Screenshot 2022-09-12 at 11 25 55" src="https://user-images.githubusercontent.com/57895305/189619499-aeb0541a-294e-45ad-9ef4-0453eb94c4fe.png">
