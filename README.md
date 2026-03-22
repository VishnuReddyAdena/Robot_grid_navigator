# Robot Grid Navigator
Robot Grid Navigator is a Java-based desktop application that simulates and visualizes pathfinding on a 2D grid. It uses Dynamic Programming to calculate the total number of unique paths and the minimum cost required to travel from the start (top-left) to the destination (bottom-right) while avoiding obstacles.

🚀 Features
**Custom Grid Input:** Users can define the number of rows and columns for the simulation.
**Obstacle Mapping:** Interactive setup to mark specific cells as "Free" (0) or "Obstacles" (1).
**Cost Analysis:** Assign individual traversal costs to each free cell to simulate varying terrain difficulty.
**Pathfinding Logic:**
    **Path Counting**: Calculates the total number of valid ways to reach the destination.
    **Min-Cost Path:** Identifies the most efficient route based on accumulated cell costs.
**Live Visualization:** A Swing-based GUI (PathVisualizer) that updates cell colors in real-time to show the robot's progress and the final calculated path.
An interactive Java application that visualizes pathfinding algorithms on a customizable 2D grid. The robot navigates from the start (top-left) to the destination (bottom-right), avoiding obstacles and calculating the most efficient route based on cell costs.

## 🚀 Features
- **Custom Grid Creation**: Define any $N \times M$ grid size.
- **Interactive Obstacle Placement**: Manually set cells as free (0) or obstacles (1).
- **Cost Analysis**: Assign traversal weights to cells to simulate different terrains.
- **Pathfinding Intelligence**:
    - Calculates the total number of unique paths.
    - Determines the **Minimum Cost Path** using Dynamic Programming.
- **GUI Visualization**: Real-time visual feedback using Java Swing, highlighting the robot's journey and final path.

## 🛠️ Project Structure
- `Main.java`: Handles initialization and the main program loop.
- `Grid.java`: Stores grid data, cell types, and cost values.
- `PathCalculator.java`: Contains logic for path counting and cost optimization.
- `PathVisualizer.java`: Manages the GUI window and cell color updates.
- `RobotNavigator.java`: Executes the navigation sequence.

## 🚦 How to Run
1. **Prerequisites**: Ensure you have Java JDK (8 or higher) installed.
2. **Compile**:
   ```bash
   javac *.java
