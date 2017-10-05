# Name
**CommonSync**: Collaboration Platform that allows individuals with certain interests and skills to connect and work!

# Team
- **Spencer Ortega**, Project Manager/Product Owner
	- Email: sportega@csumb.edu
	- Github: https://github.com/SpencerOrtegaTW
	- Slack: @sportega
- **Cody Parker**, QA Manager 
	- Email: coparker@csumb.edu
	- Github: https://github.com/coparker
	- Slack: @coparker
- **Jesus Perez**, Chief Software Architect 
	- Email: jesuperez@csumb.edu
	- Github: https://github.com/jesumperez18
	- Slack: @jesus_perez
- **Alex Rodriguez**, Chief System Engineer
	- Email: alerodriguez@csumb.edu
	- Github: https://github.com/alerodriguezz
	- Slack: @alerodriguez

# Deliverables
The aim is to have a minimum viable product that will be used as a collaboration platform. The user will be able to create a profile and use core features such as:

- Connect with individuals that want to collaborate on certain projects / or things, information will be displayed based off his/her interests and will use geolocation using the google API if the individual allows it.
- Will be able to have a network based on skills/interests/hobbies this will be like a friend list.
- Will be able to display what he/she wants to acquire from the end user. This will be used to match users.
- Will also be able to display what he/she can bring to the table to help others in his/her immediate network. This will also be used to match users.

# Motivation
The world is filled of unfinished projects, with concepts ranging from Art to Technology and everything inbetween. A helping hand can be the ultimate factor in the finalization of these tangible ideas, which can be seen by the efforts of Crowdsourcing. We are creating the Common Sync Collaborative platform to offer an innovative environment to work on these projects with other like minded individuals locally and/or remotely.

# Approach and Technologies
- **Manage Deadlines**: Trello
We will use Trello to meet our deadlines.
- **Version Control**: Github
The way that we are going to manage changes to code and how we will document our progress.
- **Platform**:  Node/JS, HTML, CSS with Bootstrap and Jquery ,Heroku
 We’ll be building a web app using  Node Js in the backend and HTML in the frontend with different frameworks that support it. This will be done through the cloud9 IDE. This will also allow us to work asynchronously from remote places. Our web app will live in Heroku.
- **Back end**: Node Js
Our application logic will be implemented in Node.js and will run within Heroku. We will also be able to run unit tests easily with mocha and chai.
- **Database**: Firebase
We will be using firebase to handle user credentials and information. The fire base capabilities that we hope to work with are the real time database and Authentication features.
- **Web client**:
 HTML/Bootstrap/jQuery/Javascript/CSS will be used for the frontend
- **User Login**:
Google firebase authentication will be used for user login ([Visit Firebase Authentication](https://firebase.google.com/products/auth/)).
Firebase Authentication aims to make building secure authentication systems easy, while improving the sign-in and onboarding experience for end users. It provides an end-to-end identity solution, supporting email and password accounts, phone auth, and Google, Twitter, Facebook, and GitHub login, and more.

![](https://github.com/SpencerOrtegaTW/CommonSync/blob/master/images/tech-setup.png)
# Dependecies and Risks
We are currently exploring google firebase so we can use it for authentication and to store user credentials. As of now no one has experience using this technology so it will take time to learn about it. Also we have started playing around with node.js but there will still be some more learning to do. We rely heavily on heroku to deploy our web app so we have a dependency on them.

# Milestones
### Milestone 1
At the end of milestone 1, we plan to have a solid understanding of the the tools that we will be using in the course of this project. We will also have begun connecting our technology stack.

### Milestone 2
By the second milestone we will have the user login implemented on top of Firebase, will be able to navigate between pages, and begin developing an algorithm to link users based on common interests. 

### Milestone 3
For the last milestone we aim finish up the final touches on the Common Sync web app. This milestone will mainly include debugging/testing of our software and making the user interface presentable for deployment. 
