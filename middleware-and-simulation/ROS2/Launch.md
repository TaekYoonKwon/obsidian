The launch system in ROS2 helps users to **describe the configuration** and then **execute them exactly as described**. The scope of configurations include:
- What programs ([[Node]]) to launch
- Where to run them
- What arguments to pass to them
- ROS specific conventions which make it easy to reuse components
After launching the program, the launch system is also responsible for **monitoring the state of the processes** and **reporting/reacting to changes in their status**.

Typically launch files are written as a Python file, which is then executed by ROS2 CLI tool, `ros2 launch`. 