# Concept
A Maze is a ordered collection of Units. Each Unit is a [instance of a prefab](http://docs.unity3d.com/Manual/InstantiatingPrefabs.html) which is added to the Maze.
The Maze itself should also be persisted as a [Prefab](http://docs.unity3d.com/Manual/Prefabs.html). So it can be reused throughout several Scenes or even paradigms.

![A maze](images/create_maze/maze.png "A maze")


# Create a Maze
The creation process is implemented as a workflow within an EditorWindow.


1. Choose or Create a Unit prefab
2. Set Dimensions of the Maze
3. Choose Edit Mode
    - Add or RemoveUnits
4. Choose Selection Mode
    - Select Units
    - Press Merge Units to get Pathways
**Do not remove walls manually! It could cause issues with the export function since open or closed walls are not encoded correctly!**
    
5. remove one or more walls to get an entrance
6. *NOT WORKING PROPERLY* Bake the Maze to a single mesh
7. Save the Maze as a Prefab somewhere in your project

# Use a Maze

1. Just Drag and drop the Prefab of a Maze to the Scene
2. From a Script call:
```cs
var maze = FindObjectOfType<beMobileMaze>();
maze.MazeUnitEventOccured += OnMazeUnitEvent;
```
to get access to the Events published by the Maze.
3. Process the Event 
