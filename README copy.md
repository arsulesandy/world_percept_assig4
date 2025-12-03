# world_percept_assig4

Please provide a ReadMe file with the instructions you use to run your solutions

For example:

To run this package, do:

First indicate where the new gazebo world is located:

In the docker container do:

`export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:/home/user/exchange/ssy236_karinne/src/world_percept_assig4/  `

`source /home/user/exchange/ssy236_karinne/devel/setup.bash`

`roslaunch world_percept_assig4 gazebo_ssy236.launch`

In the PSL lab do:

`export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:/home/student/ros/workspaces/ssy236_karinne/src/world_percept_assig4/  `

`source /home/student/ros/workspaces/ssy236_karinne/devel/setup.bash`

`roslaunch world_percept_assig4 gazebo_ssy236.launch`

Task 1:

Run the XXX node

`rosrun world_percept_assig4 XX_node`

Task 2:

Run the client node

`rosrun world_percept_assig4 percept_node`

Task 3:

Launch the service node

`roslaunch world_percept_assig4 XXX_node`
