# ROS2 Pixi
Oficial documentation -> https://pixi.prefix.dev

## Installation
More info: https://pixi.prefix.dev/latest/installation/
```bash
# Install Pixi
curl -fsSL https://pixi.sh/install.sh | sh
# Restart your terminal or source your profile
source ~/.bashrc 
# Check if Pixi is installed
pixi --help
```

## Test 1 - Turtlesim
1. Execute the following command to run the Turtlesim node:
```bash
pixi run ros2 run turtlesim turtlesim_node
```

2. In another terminal, execute the following command to run the Turtlesim teleop node:
```bash
pixi run ros2 run turtlesim turtle_teleop_key
```

3. Use the arrow keys to control the turtle in the Turtlesim window.

## Test 2 - ROS2 Talker and Listener
1. In the first terminal, execute the following command to run the ROS2 talker node:
```bash
pixi run ros2 run demo_nodes_cpp talker
```

2. In another terminal, execute the following command to run the ROS2 listener node:
```bash
pixi run ros2 run demo_nodes_cpp listener
``` 

3. You should see the talker node publishing messages and the listener node receiving them in their respective terminals.
