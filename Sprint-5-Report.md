Prepared by: Kirk LaMaire, Aaron Zhao, and Hunter Chopp

## Intended Progress

Team Visualize’s goal for this sprint was 

Hunter’s goal for this sprint was to fix the communication errors between the python backend and the Nebula server.  After implementing Socket.io into the nebula server, Hunter worked to create a new Socket.io connector so that the backend and server are able to communicate.

Kirk’s goal for this sprint was to get the communication between Python and JS working.  

Aaron’s goal for the sprint was to fix the communication error between Python and JS server. 

## Progress Reflection

Hunter managed to create a new Socket.IO connector that functioned similarly to the ZeroMQ connector.  As this was not working well, he also created a simple print connector, to help diagnose some of the issues that we were facing.  

Kirk used the connectors that Hunter created to attempt to fix the communication issues.  

Aaron learned how to use socket.io to send an object from server to client and send the object from a client to server as well.He tried to use io-stream to fix the connection issue.

## Problems Encountered

Hunter found that while it seems that the server is now actually attempting to communicate through the connector, some new errors occurred.  These errors mostly have to do with finding some of the modules needed for the communication to occur.

Kirk found that after struggling with finding the errors that were popping up, it was discovered very late in the sprint that one of the main issues that we were actually running into was that the CSV files were formatted in a way that the line reader we were using was failing to properly parse them.  This inability to read the data is where our true problems lied.  Once we fixed the CSV files we were able to read them in correctly and began getting more connector errors concerning Python's inability to find our custom modules.  This problem should be an easy fix.

While Aaron tried to use io-stream. The data that transferred to client was incorrect. The socket.on function error exists. 

## Projected Progress


Hunter plans on fixing these modules errors so that the connector, and Andromeda model start working correctly 

Kirk plans to fix the errors we are getting in association with the modules not being able to be found and hopes to get the communication up and running early in the sprint.

Aaron plans to fix the errors using pipe and io-stream. 



## Update Of burndown Chart
![Sprint 5 burndown](https://github.com/chopph/Images/blob/main/Burndown%20Sprint%205.PNG)

The team decided to not close any issues for this sprint.  While we have made some progress, we still need to get the same portion of the project working.  These will be the last issues of our project.

## Teamwork Reflections
The team is doing well in making progress on the project, along with creating a descriptive poster for our project.  One thing the team has struggled with is finding enough times for collaborative work.


## Conclusion
Overall the team is very close to completing the project.  Once some errors are fixed we should be able to get some messages passed between the backend and the Nebula server.  When we are able to do this, we will be able to move on to documentation for any future work that will be done on the project.
