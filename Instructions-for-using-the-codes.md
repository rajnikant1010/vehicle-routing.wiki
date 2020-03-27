Optimization Algorithm:



MATLAB Simulation:

The simulation can be performed using MATLAB. Once the optimal trajectory and corresponding WPs are obtained using the offline optimization algorithm, they are required to be provided in the ">>param.m" file. The param file contains the parameters that are necessary to be set (such as the velocity of the vehicle, sensing range of the sensors, etc. Then using the ">>RunSimulation.m" file, the simulation can be executed.

Hardware Experiment:

The hardware experiments are performed using ROS. We are using Turtlebot 2.0 as our vehicle, AR tags as our markers and MOCAP to compare the performance of our algorithm in comparison to true data.

External packages used:
* AR Track Alvar (for AR Tag detection using cameras)
* Astra (for using Astra cameras)
* Turtlebot (Vehicle communication with ROS)

Running the code:
1. roscore
2. roslaunch astra_launch astra.launch
3. roslaunch turtlebot_bringup minimal.launch
4. roslaunch ar_track_alvar
