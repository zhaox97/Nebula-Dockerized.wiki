# Feasibility Study

![](http://www.nasa.gov/sites/default/files/thumbnails/image/hubble_ngc2024_flame1_wfc3_ir_display.jpg)

## Overview
Nebula is a node.js server that acts as a visualization controller for multiple different systems.  The two main systems are Andromeda and Cosmos, which are both visual analytics systems.  Andromeda supports exploratory analyses of high-dimensional data, while Cosmos supports exploration of large text datasets. The main goal for this capstone project is to update the backend of Nebula.  Python 2.7 is currently used for Nebula, and as a result many modules are now deprecated.  This will lead to issues with many other portions of the code, including Python modules, node.js server, and the Docker code.  These will all likely need updating in order to work with newer modules.

## Languages
We will be using mostly Python and JavaScript

## Libraries and Tools
### zerorpc
We will be using zerorpc to connect the backend python code with the node.js server. 

### node.js
We will be using node.js for the web server which allows users to access and interact with the multiple data visualization systems.

### 2to3
We will be using the Python development tool 2to3 in order to automate some of the simpler conversions from Python 2.7 to 3.

### Docker
By taking advantage of Docker’s methodologies for shipping, testing, and deploying code quickly, we can significantly reduce the delay between writing code and running it in production.

### Docker-Compose
Docker Compose is a tool for defining and running multi-container Docker applications. It uses YAML files to configure the application's services and performs the creation and start-up process of all the containers with a single command. 

## User Interface
When users access one of the multiple systems, they will first be able to either upload a dataset from their filesystem, or they may choose one of the default datasets provided.  Users can then manipulate the resulting visualization, in order to make observations about certain attributes.

## Code Repository Organization
### Branching
(Changes may be made to the overall branching structure)
#### Main Branches
##### Master
This branch always reflects a production-ready state. All changes to this branch will need to be reviewed and approved by all team members and Dr. Dowling.
##### Develop
This branch reflects states with the latest delivered development changes for the next release. Most of the pull, commit, and push requests will be done with the branch.
#### Support Branches
##### Feature Branch
Our feature branch is a little different from a normal project. Instead of creating new features. We will be using this branch to update each feature we’ve already had.
##### Report Branch
Report branch will do the documentation stuff and report any bugs or failures we have. For those bugs or failures, we will need to report our potential solutions as well.

![](https://keep.google.com/u/0/media/v2/1JmE-5-sIgZCXAP8UDnNexXU_VAp4VkqEX5jFuHPcKNLcQwmuSBMI-ZHsqDhMEms/1xPCf0Sk3njGSFkBkz8Bkw3MLuG8yxp2BmEX2MBJkmZzlgxeOtS3zPXa_EzOfxrCj?sz=512&accept=image%2Fgif%2Cimage%2Fjpeg%2Cimage%2Fjpg%2Cimage%2Fpng%2Cimage%2Fwebp)

### Repository and Submodules
#### Nebula-Dockerized
This repository contains three other repositories.  Each of these contain the different systems that make up Nebula.This repository serves as a potentially simpler way of installing and launching all our web applications. This build of the project opts for using Docker as a means of virtualization. 
#### Nebula
This repository contains Nebula, which acts as the visualization controller.
#### Cosmos-Omniview
This is the "Omniview" feature of CHITA 2017. It is meant to run in conjunction with the CHITA tool. It is intended to be a user's first entry point to CHITA. It provides a map, camera, and geographical bounding box on/of the data available to CHITA search.
#### Nebula-Elasticsearch
Elasticsearch is a distributed RESTful search engine built for the cloud. Features include:
- Distributed and Highly Available Search Engine.
- Multi Tenant with Multi Types.
- Various sets of APIs.
- Document oriented.
- Reliable, Asynchronous Write Behind for long term persistence.
- (Near) Real Time Search.
- Per operation consistency.
- Open Source under the Apache License, version 2 (“ALv2”).

## Development
Our project will be developed within the Ubuntu 20.04 virtual environment. Each of us will be downloading the virtual box with the same configuration to uniform our working environment. We may write or test our code on our local OS with any IDEs we are comfortable with. But eventually, we will need to upload our codes to the virtual machine and use Docker to build, view, and test our products. 

## Non-trivial Requirements
### Nebula Pipeline Structure
Each of the three main components, Models, Data Controllers, and Connectors, have a base class defined within the pipeline module. New instances of these components simply need to overwrite the methods defined in these classes as they are described in the comments. 

![](https://keep.google.com/u/0/media/v2/14Q_Pn8w0QcYt_v3q5bZk1hKSIVIPlz5PRbaMJQ7TU7GIOSV2j6IT66KAsivLrIJE/14kq61JmpJYo6sD3kDpzekBXAE-THXWx38liPp8ZPxAGbFC5nscPFRmijqUzZstSG?sz=512&accept=image%2Fgif%2Cimage%2Fjpeg%2Cimage%2Fjpg%2Cimage%2Fpng%2Cimage%2Fwebp)


### Data Controllers
The Data Controller mediates access to whatever underlying data is being visualized. While essentially operating as a Model itself, it has one extra key function: its get method. Visualizations can use this get method to directly access the underlying data or metadata without having to run an iteration of the pipeline.
### Models
Models are the main data processing components of a pipeline. They have two main pieces: the forward algorithm and the inverse algorithm. User interactions trigger running all inverse algorithms along the pipeline in order to interpret the interaction. Each Model is capable of short circuiting itself, which cuts the pipeline short and starts the forward pipeline immediately from that same Model. The forward algorithms for each model use the new parameters learned by the inverse algorithms. After each forward algorithm is run, the resulting data is passed back to the visualization through the connector.
### Documentation
Dr. Dowling has emphasized the importance of well documented code for this project.  Dozens of people have contributed to this project in the past, and more will in the future.  For this reason, it is important that we include clear inline comments so that others may more easily make updates in the future.  We will also need to update the README file with instructions on how to run the project after our updates have been made.

## Team Considerations
I’m pretty sure we could find a better way like agile or waterfall methodology. As we just finished setting up our virtual environment, we’re still struggling to find the best way for us. But currently we’re familiarizing ourselves with the huge project and we started with updating the python files within the Nebula pipeline folder.

## Testing
Since Nebula is an existing project that we are updating, we are able to view what the final product should look like.  One of our objectives is to maintain the same functionality as the previous version.  We will be able to compare the results of our updates to ensure that all features function properly.

## Deliverance and Milestones
### Sprint 1
Update Python from 2.7 to 3
### Sprint 2
csv data controller
### Sprint 3
Andromeda Mode
### Sprint 4
Update Python Modules
### Sprint 5
Update Node.js Server
### Sprint 6
Update Docker
