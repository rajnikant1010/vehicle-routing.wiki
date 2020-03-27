**Optimization Algorithm:**


***

**MATLAB Simulation:**
The simulation can be performed using MATLAB. Once the optimal trajectory and corresponding WPs are obtained using the offline optimization algorithm, they are required to be provided in the ">>param.m" file. The param file contains the parameters that are necessary to be set (such as the velocity of the vehicle, sensing range of the sensors, etc. Then using the ">>RunSimulation.m" file, the simulation can be executed.

***

**Hardware Experiment:**
The hardware experiments are performed using ROS. We are using Turtlebot 2.0 as our vehicle, AR tags as our markers and MOCAP to compare the performance of our algorithm in comparison to true data.

***

**External packages used:**
* AR Track Alvar (for AR Tag detection using cameras)
* Astra (for using Astra cameras)
* Turtlebot (Vehicle communication with ROS)

***

**Running the code:**

A. Execution of launch files:

   1. roslaunch astra_launch astra*.launch (depending upon the setup, it's either astra.launch for single 
      camera, or astra1 astra2, etc. for multi camera setup. Multiple such files might be needed to be 
      launched depending upon multi camera setup)
   2. roslaunch turtlebot_bringup minimal.launch
   3. roslaunch ar_track_alvar pr2_bundle* (choose the appropriate launch file depending upon setup)
   4. Launch MOCAP if needed (we are using vrpn client ros)

B. Steps to run the estimation and routing algorithms:

   Either modify and run the ekf_turtle_bot.launch file, OR perform rosrun on the following in the 
   specified order:
   1. param_bot.py (modify waypoints and LMs according to need)
   2. range_ar_tag.py (for actual sensors) or sensors.py (for simulated sensors or combination of actual 
      and simulated sensors)
   3. ekf_bot.py
   4. wp_ctrl_bot.py

***
