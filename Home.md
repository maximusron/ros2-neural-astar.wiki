# Welcome to the ros2-neural-astar wiki!

### A quick rundown of the project:

An attempt to create the first ROS2 plugin for a data driven machine learning approach to search-based planning.

Neural A * reformulates a canonical A* search algorithm to be differentiable and couple it with a convolutional encoder to form an end-to-end trainable neural network planner. Neural A* solves a path planning problem by encoding a problem instance to a guidance map and then performing the differentiable A* search with the guidance map. By learning to match the search results with ground-truth paths provided by experts, Neural A* can produce a path consistent with the ground truth accurately and efficiently.

Omron's extensive experiments confirmed that Neural A* outperformed state-of-the-art data-driven planners in terms of the search optimality and efficiency trade-off. Furthermore, Neural A* successfully predicted realistic human trajectories by directly performing search-based planning on natural image inputs.

### Goals:

A testbench ROS2 plugin which allows for testing of neural A* in commonly simulated indoor mobile robot environments.

### Roadmap:

- [ ] Setting up a simulation environment - Turtlebot3 with Nav2 on Ubuntu 18.04, ROS2 Humble, SLAM Toolbox
- [ ] Dataset collection with TB3
- [ ] Evaluation on Vanilla Neural A*
- [ ] Model retraining and Encoder-Decoder network optimisation for CostMaps
- [ ] Creating the Neural A* node that runs realtime on subscribed CostMaps
- [ ] Developing the planner plugin to be compatible with Nav2's planner server virtual methods.

Future considerations:

* Improvements along the lines of adding a parameter interface between the planner plugin and the Neural A* node that allows for tuning and configuring the planner.
* Adding new heuristics and inclusion of Ackermann and Omnidirectional dynamics.


