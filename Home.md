Welcome to the openroberta-lab wiki!

We forked [OpenRoberta Lab](https://github.com/OpenRoberta/openroberta-lab) in order to create a virtual robotics contest, the [RoboRAVE Cyberspace](https://www.roborave.de/de/roborave-cyberspace).

The idea is to add one or more RoboRAVE tracks to the Open Roberta Lab, let the kids code and upload their solution. At live events the solutions are run on our server and scored automatically. 

3 RoboRAVE Challenges have been added so far:

- LineFollowing
- Labyrinth
- Rainbow

...with 3 difficulty levels each:

- ES (Elementary School)
- MS (Middle School)
- HS (High School)

[Brief introduction to the challenges](https://www.roborave.de/de/roborave-cyberspace)

[Detailed rules](https://www.roborave.de/images/documents/2020_cyberspace_en.pdf)

# Hacking OpenRoberta Lab

## Development environment

- Step 1: [Clone the repository and compile](https://github.com/OpenRoberta/openroberta-lab#step-1-clone-the-repository-and-compile)
- Step 2: [Make sure you have a database](https://github.com/OpenRoberta/openroberta-lab#step-2-make-sure-you-have-a-database)
- Step 3: [Importing into Eclipse](https://github.com/OpenRoberta/openroberta-lab/wiki/Importing-into-Eclipse) or [Importing into IntelliJ](https://github.com/OpenRoberta/openroberta-lab/wiki/Importing-into-IntelliJ)

## First RoboRAVE Demo

To implement a first RoboRAVE Challenge demo only changes in [simulation.js](https://github.com/phaenovum/openroberta-lab/blob/feature/roborave-de/OpenRobertaServer/staticResources/js/app/simulation/simulationLogic/simulation.js) were needed.

The relevant changes can be seen in Commit 8a818efd300702e425b4978f9765e3fd3e99cf07.

## Running your own server

[Instructions to setup and run the test and prod server using DOCKER container (2020-06-08)](https://github.com/OpenRoberta/openroberta-lab/blob/develop/Docker/_README.md)

# Further Changes

We added some features we were missing from original ORL:

- random selection of a background image to achieve a random arrangement of the colors of the paths in Rainbow Challenge MS/HS 
- positioning of multiple objects/obstacles to set the walls in the Labyrinth Challenge and to mark the path ends in the Rainbow Challenge
- invisible waypoints to check if the robot reaches a goal on the intended path (e.g. black line in LineFollowing Challenge) and calculate points accordingly
- A stopwatch to measure the time to reach the goal and award points accordingly.

We have also integrated ORL into our Team Management Portal so that teams can upload their solutions and points will be scored automatically. But these changes are reverted on the branch [feature/roborave-de](https://github.com/phaenovum/openroberta-lab) since the code of our Team Management Portal has not been published (yet).

# Future Development

Meanwhile we are working on our own simulator for ORL. It has mainly 2 new features:

- simple physics by integrating [matter.js](http://brm.io/matter-js/)
- reproducible simulation independent of the running hardware - i.e. the simulation does not depend on the FPS of the displaying device