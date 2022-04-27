Prepared by: Hunter Chopp, Kirk LaMaire, and Aaron Zhao

# Abstract
Nebula-Dockerized is a container that holds three modules that can be used for data visualization. These three modules are Nebula, Omniview, Nebula-Elasticsearch. Each module was originally written in Python 2.7. Since the inception of this program Python 2.7 has been deprecated along with some of the libraries that the program takes advantage of. Our task throughout this capstone event was to update the code and any dependencies to Python 3 and any updated version of used programs. These other used programs include Docker, Node.js, and any other utilities that may need to be updated along the way.

# Introduction
The main module we focused on was Nebula, which acts as the visualization controller. It is a Node.js server that makes use of WebSockets to synchronize actions across multiple clients. The logical flow is as follows: clients submit a join message to the room they wish to join. This room is a string specifying different instances of visualizations to connect to. Currently, the client automatically connects to a room called default. If the room the client connects to already exists, the client will be synced with the current state of the visualization. Otherwise, the room will be created and initialized as an empty visualization.

# Nebula

(will insert picture here)

### nebula.js
The nebula Node.js module contains the heart of the logic pertaining to the displaying of the data and the pipeline. The ports to run the pipeline on are hard coded within this module. It also handles the core WebSocket logic by listening for incoming WebSocket connections on the web server, handling tracking rooms and clients, and synching messages between them. It is loaded as a module from app.js.

### Nebula-Pipeline
This part of the project was originally created with Nodeclipse.  Nodeclipse is a free open-source project that grows with your contributions.

### Pipeline Components
Each of the three main components, Models, Data Controllers, and Connectors, have a base class defined within the pipeline module. New instances of these components simply need to overwrite the methods defined in these classes as they are described in the comments. The structure of a pipeline can be seen in the following figure:
(will insert picture here)

## Technical Detail

**Libraries and Tools**
ZeroMQ: connect backend Python with Node.js server (Later went away from using this module)
Socket.io: Now used as tool to connect backend JS server to backend Python code
2to3: Update Python code from Python2 to Python3
Docker: Deploy project across multiple domains. Used so that users can run the program regardless of OS
Node.js: Develop and maintain web server

**Working environment**
Ubuntu 20.04
Nebula: Node.js Server uses web socket to synchronize actions across clients
Backend: Python3.

# Software engineering ethical principles used
1.01. Accept full responsibility for their own work

Throughout the project the team was successfully able to take responsibility for our own work.  Clockify was helpful in tracking and documenting the work that we had completed throughout the week, so that we could review during our weekly meetings.

3.07. Strive to fully understand the specifications for software on which they work.

The team put a lot of time into researching the specifications of all of the software we used throughout the project.  Many of the technologies we used were new to us, so we were sure to review documentation and guides to make sure we were up to date with the software we used.

3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

We made sure to document the changes we made including many inline comments, along with documenting additional commands we used during development.  We also had instructions on how to complete a local installation, so that future developers could quickly get up to speed and work on the project.

3.15. Treat all forms of software maintenance with the same professionalism as new development.

This was a very important principle throughout our development process.  Since we were working on an existing project, we made sure to put full effort into completing the maintenance on Nebula.

6.08. Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.

We were sure to do this, as with each weekly meeting, we were sure to update each other on errors we found, along with working together to find solutions to those errors.

7.02. Assist colleagues in professional development.

The team was able to assist each other in getting up to speed on certain topics.  Also if a team member was absent from a meeting, we were able to fill them in on what they missed so that they would not fall behind.

8.03. Improve their ability to produce accurate, informative, and well-written documentation.

As this was a very large project, documentation was very important.  We were sure to leave clearly written documentation, and strived to make sure it was well-written.

8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.

Since we used Ubuntu to develop this project, we had to make sure we were proficient in using it, as it took time to find the correct version to work with our updated software.

# Teamwork Reflection
We had weekly meetings with groupmates and Dr. Michelle Dowling. We worked effectively together. One good aspect was we communicated frequently through Slack to solve problems and discuss each other's progress. We understood each of our strengths and made sure they were used. 

# Conclusions
Throughout this semester our team was able to update most of the code in Nebula. Since the project was created about 7 years ago, many tools, files, and servers were deprecated. So we needed to spend a lot of time to learn and understand the structure, code, and use of related tools of this Project. We updated the python files to Python3. The biggest improvement was that we fixed the connection issue between the node server and the Python backend. We also finished up the documentation so that other students or Professor Dowling herself can continue to develop this project.

## Major Challenges Encountered
The most time consuming part of the project was fixing the connection issue between the Python backend and the Nebula server.

### ZeroMQ
We faced numerous issues using ZeroMQ that eventually led to us switching to Socket.io.  ZeroMQ did not support the functionality we were looking for once all updates were completed.  The previous version of ZeroMQ made bi-directional communication trivial and just as easy as one directional communication.  Later versions of ZeroMQ were difficult to grasp on how exactly two way communication could be handled.

### Socket.io
After making the switch to Socket.io we still encountered many problems, some related to the communication and others unrelated.  We began to shoot for completion of the project to be an actual established pipeline between the Python code and the NodeJS code.  We were able to make that connection happen just as the clock struck twelve.

## Future Work
In the future, the connection between the Python code and Nebula, on the server side, will have to be improved. This improvement will ensure that the data sets are properly passed from the user input to the Python calculations and then back to the user frontend.  Once the improvement is made in communication, it will take a repeating of the process to get each toolset working, as they are each at the same stage in the updating process.

## Keys to Success
The biggest key to our success on this project was our ability to communicate.  We were always saying what troubles we were running into and what we did to overcome them when others ran into those same issues.  Another key to our success was that we all attacked the same problems throughout the project.  I understand that this may not be a traditional way of doing things but for a project like this where work on the next step literally can't be done until the previous step is complete, working like that is essential.  Because we were all working on the same problems concurrently we were all able to come at the problem from a different direction and from a different head space.  This caused us to solve problems much faster and get over hurdles that may have not been possible, or at least taken much longer.  