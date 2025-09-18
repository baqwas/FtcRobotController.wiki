This OpMode is designed to manage a grid-based representation of the field for navigation. It's a foundational component, not a full OpMode, so its specifications focus on its role within a larger system. 
## Program Specifications 
This program manages a 2D boolean grid representing the FTC field. The grid tracks the presence of obstacles at discrete coordinates. Its primary function is to provide a simplified, abstract map for pathfinding or obstacle avoidance algorithms. 
* **Grid Dimensions**: The grid's size is configurable upon initialization. The dimensions (rows and columns) should correspond to a logical partitioning of the FTC field. 
* **Obstacle Representation**: Each cell in the grid holds a boolean value: true indicates an obstacle is present, while false indicates the cell is clear. 
* **Core Functionality**: The program provides methods to: 
    * _Add an obstacle_: Mark a specific grid cell as occupied. 
    * _Remove an obstacle_: Mark a specific grid cell as clear. 
    * _Clear the entire grid_: Reset all cells to a clear state. 
    * _Check for obstacles_: Determine if a given cell is an obstacle. 
* **Input**: The program receives (row, col) integer coordinates to interact with the grid. 
* **Output**: The program's output is limited to boolean values indicating the presence of an obstacle. 
## User Interface Instructions 
This component does not have a user interface itself, as it is a back-end class intended to be used by other parts of the robot's code. Therefore, there are no direct user-facing instructions for this specific program. The functionality it provides would be integrated into a larger OpMode, such as a pathfinding routine, and the user would interact with the controls of that OpMode. 
 
<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki/OpModes)>