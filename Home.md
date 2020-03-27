**Welcome to our Vehicle Routing wiki!**

**About our project:**

In this project, our main goal was to develop a combinatorial optimization problem in order to aid path planning and navigation in GPS denied or restricted environment. Most existing path planning algorithms rely upon GPS for localization. Therefore, disruption of GPS signals, by intention or otherwise, may render these algorithms ineffective. We circumvent this issue by considering the injection of objects of interest called Landmarks in the environment with which autonomous vehicles can communicate. We develop a joint optimization problem where our aim is to find out the combined cost of travel (TSP) and Landmark placement at potential placement sites using Mixed Integer Linear Programming (MILP) technique. We further improve upon this by considering limited sensor Field-of-view to widen the scope of different sensors available. For routing and navigation, we estimate the states of our vehicle using Extended Kalman Filtering (EKF) technique and information from the Landmarks.

This repository contains hardware and simulation codes jointly developed by teams from the Texas A & M and the University of Cincinnati.
