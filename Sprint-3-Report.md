Prepared by: Kirk LaMaire, Aaron Zhao, and Hunter Chopp

## Intended Progress

Team Visualize’s goal for this sprint was to get Andromeda functioning correctly by updating the JavaScript code along with updating npm and node.js. 

Hunter’s goal for this sprint was to work on the JavaScript code in order to get Andromeda functioning correctly.  He planned on updating the version of npm and node.js to the latest version, and then fixing problems accordingly.  

Kirk’s goal for this sprint was to continue to figure out the communication between Python and the web server.  I was unsuccessful on figuring the issue out.  We have abandoned the way we were previously attempting to connect and moving forward with a new one.

Aaron’s goal for the sprint was to work on the app.js and nebula.js in order to fix the failure of loading data. He planned to debug those files and learn about socket.io and try to find a solution.

## Progress Reflection

Hunter believes that this sprint did not go as expected, as the team ran into unexpected issues with the code.  He believes that the team may have been too ambitious for this sprint considering both spring break occurred during this sprint, and did not anticipate the issues with the code  the team faced.  Hunter thinks that for the next sprint the team should be more reserved in what we plan on accomplishing.

Kirk feels as though the progress that was made in this sprint is quite lack luster.  We were really not able to get very far in getting done what we set out to do.

Aaron also encountered the same issue. The team ran into some unexpected error while loading data. The team needs to put in some effort to fix the error. We are pretty close since it should be the syntax issue. As long as we find the right syntax of ZeroMQ, we will figure it out. 

## Problems Encountered

While Hunter and the team were able to get Andromeda partially working, the communication between the Nebula server and the python backend was full of unexpected issues.  Most of the sprint was spent attempting to get the ZeroMQ working correctly, yet no solution was found.  The team is now considering switching gears and using socket.io for this communication, which will set our progress back a bit and may be increasing the scope of our project.

Kirk encountered a great deal of problems trying to get the Python side of the project to communicate with the webserver side.

The problem Aaron have is the connection failure between Nebula server and python backend. Our team is working hard to find a solution to fix the error. 

## Projected Progress


Hunter Plans on giving ZeroMQ a few more attempts but is expecting the switch to socket.io.  Hunter believes that he and the team can complete most of this within this sprint, but some issues may be backlogged into the next sprint. 

Kirk intends to complete the communication problems and have a more robust service available for the client.

Our team is working hard to find the right syntax of using ZeroMQ. Aaron believes as long as we find the it, we could make a huge progress.
We plan to figure it out by the next sprint and try to update the python backend and some of the clients as well.

## Update Of burndown Chart
![sprint 3 burndown](https://github.com/chopph/Images/blob/main/burndown%20chart%20march%2013.PNG)

## Teamwork Reflections
The team has continued to work together to solve the main bugs required to complete Andromeda.  While we have faced some setbacks and had to make some decisions, we have been able to put in good effort in order to complete a working product by the deadline.



## Conclusion

Overall the team is not far off from making Andromeda a fully working tool.  Despite facing some setbacks, the team will likely be able to Once the team is able to fix the communication issues originating from the Nebula server, we can move on to fixing any problems that may arise in the python backend.  Depending on how well this goes the team may be able to expand to other tools in Nebula, but for now the main focus is to make sure Andromeda is working correctly, along with updating the documentation once it is complete.