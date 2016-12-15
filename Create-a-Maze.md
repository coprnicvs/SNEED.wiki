# Concept
A Maze is a ordered collection of Units. Each Unit is a [instance of a prefab](http://docs.unity3d.com/Manual/InstantiatingPrefabs.html) which is added to the Maze.
The Maze itself should also be persisted as a [Prefab](http://docs.unity3d.com/Manual/Prefabs.html). So it can be reused throughout several Scenes or even paradigms.

![A maze](images/create_maze/maze.png "A maze")

# Create a Maze
The creation process is implemented as a workflow within an EditorWindow.
To get access to the Window, choose the ***SNEED -> Maze -> Creation workflow*** Option from the SNEED Menu.

Step 1: When the Workflow shows up and their is no maze selected, it's just one option to set the Workflow in a creation mode. Click ***Maze Creation*** and the ***New***. 

![Maze Creation workflow](images/create_maze/step1_a.png "Maze Creation Window")
![](images/create_maze/step1_a.png)
Step 2: Define the dimensions of the whole maze and set the dimension of the units used in this maze. Than click ***Create***.

![Maze Dimensions](images/create_maze/step1_b.png "Defining Dimensions")

Step 3: Create a Unit prefab. Therefor, another assistent has been created. Get access to it through clicking the '''Create Unit''' Button. See the Documentation for the [Unit Creator](). After creating a Unit it gets automaticaly referenced to the workflow.
    If you already have an prefab representing a Unit, just drag it to the Unit prefab Object slot. 

![Unit selection](images/create_maze/step2_a.png "Unit selection")

Step 3: Now with a Unit selected you can put Units to the Grid within the Editor Scene View.


4. Choose Selection Mode
    - Select Units
    - Press Merge Units to get Pathways
**Do not remove walls manually (except the one you need to get an entrance)! It could cause issues with the export function since open or closed walls are not encoded correctly!**
    
5. remove one or more walls to get an entrance
6. *NOT WORKING PROPERLY* Bake the Maze to a single mesh
7. Save the Maze as a Prefab somewhere in your project

# Use a Maze

1. Just Drag and drop the Prefab of a Maze to the Scene
2. From a Script, call:
```cs
void Start(){
    var maze = FindObjectOfType<beMobileMaze>();
    maze.MazeUnitEventOccured += OnMazeUnitEvent;
}

private void OnMazeUnitEvent(...)
```
to get access to the Events published by the Maze during the runtime.

3. Process the Event 
