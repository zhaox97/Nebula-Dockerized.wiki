Prepared by: Kirk LaMaire, Aaron Zhao, and Hunter Chopp

## Intended Progress

Team Visual began this sprint by first updating the python code to Python 3, which prepares us for our next sprint which is updating the Docker code.


Hunter’s goal for the sprint was to update the python files and to see what errors needed to be fixed as a result.

Kirk’s goal for this sprint was to update the python files from Python 2 to Python 3, update dependencies in the package.json file, and make necessary changes to the dockerfile.

Aaron’s goal for the sprint was to update python files and Dockerfiles. Test the images, updated python files with Docker. 

## Progress Reflection


Hunter believes that the team’s first sprint went very well.  All objectives were completed and we were able to get a good start on the rest of the project.  He thinks that the team has figured out the types of errors they  will be encountering for the rest of the semester.  Hunter thinks that the team is ready to begin fully updating the docker file and then moving on to getting the project running on the updated version. 

Kirk believes that sprint 1 went about as expected.  We knew from the onset that the easiest part of this project was more than likely going to be updating the code from Python 2 to Python 3.  That showed to be true.  Beyond the updating of the code is where issues arose and Professor Dowling proved to be a huge help with improving the dockerfile and the package.json file.  Overall I feel as though we were able to get more than expected done in this sprint and have set ourselves up for success moving forward in future sprints.

Aaron believes the Python file update went smoothly, but there were some difficulties in updating the Dockerfile. Keep updating code on teamUpdate Branch. The current progress is to update the related JSONfile and related Images.

## Problems Encountered


Hunter encountered difficulties with his virtual machine while working through this sprint.  His disk was full after installing multiple libraries along with the multiple docker containers for each build.  After following tutorials he continued to face problems expanding his disk, specifically with repartitioning it.  Although this caused a slowdown, he was able to install GParted, an editor which allowed him to repartition the disk and continue working.  Hunter does not believe this will be an issue in the future.

The problems that Kirk encountered began after updating the Python code from 2 to 3.  After updating the code he began updating the dockerfile.  Updating the dockerfile was a struggle because every line of the file complained in some way.  Luckily the changes that were needed were minor and he was finally able to get the dockerfile to run correctly.  Now that the dockerfile works, Kirk is working on getting a local install of the program to make testing quicker and easier.  In this process there are a lot of dependencies that have to change in the package.json file and some of these changes can not be seen until an attempt is made to perform a local install.  Currently the local install is not complete and Kirk is working diligently to get all dependencies in line with requirements for the updated code.  

Aaron ran out of memory while updating the file. Docker-compose failed many times in the process of reconstructing docker-compose, mostly due to version conflicts with DockerImage. 

## Projected Progress


Hunter believes that after this sprint his velocity will increase.  After fixing software issues, he believes that he will not have problems in the future.  He also believes that the team can complete slightly more work during each sprint and plans to complete more work during the next one.

Moving forward Kirk believes that the team will be in a good spot to really make some head way on this project.  If things go as planned and the team works off of the momentum that we have built up we should be able to complete the core requirements of the project early and hopefully be able to complete some of the peripheral tasks that Professor Dowling has mentioned would be niceties for the project as a whole.

The next step is to update NodeJS and NPM. And fix the bugs encountered in the previous process. 

## Update Of burndown Chart
![sprint 1 burndown](https://user-images.githubusercontent.com/70980944/153670547-0f9fc89a-a143-4471-815b-63a8c8cf8d0d.PNG)

## Teamwork Reflections

The team as a whole has done a great job of working together throughout this first sprint.  Each individual team member has taken on the task of updating the Python code so as to familiarize ourselves with the way that 2to3 (the Python extension used to update the code) works.  Also, each team member has worked individually to update the dockerfile so that we can all have a good grasp of how the inner workings of the program work and so we can see what the best outcome may be for the project.  Future sprints will be much more autonomous and group members will not necessarily be working on the exact same piece of the puzzle.  However, for this sprint it was very important that each individual of the team have a grasp on this very important part of the project. 


## Conclusion
Overall, the team was able to complete all issues in the sprint.  The goal was to update 6 of the main python files to Python 3.  The following python files were updated: CSVDataController.py, SimilarityModel.py, AndromedaModel.py, Connector.py, Andromeda.py, and pipeline.py.  While the updating of the python files was not very time consuming, the errors resulting have been.  The main goal of the next sprint will be to update the Docker file, and to try and run the project after the updates are complete.  The team’s hope is that the project will run on Docker, but we may have to look towards installing and running the program locally.