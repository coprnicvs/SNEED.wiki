# Concept
A Maze is a ordered collection of Units. Each Unit is a [instance of a prefab](http://docs.unity3d.com/Manual/InstantiatingPrefabs.html) which is added to the Maze.
The Maze itself should also be persisted as a [Prefab](http://docs.unity3d.com/Manual/Prefabs.html). So it can be reused throughout several Scenes or even paradigms.

![A maze](images/create_maze/maze.png "A maze")

# Create a Maze
The creation process is implemented as a workflow within an EditorWindow.
To get access to the Window, choose the ***SNEED -> Maze -> Creation workflow*** Option from the SNEED Menu.

Step 1: When the Workflow shows up and their is no maze selected, it's just one option to set the Workflow in a creation mode. Click ***Maze Creation*** and the ***New***. 

![Maze Creation workflow](images/create_maze/step1_a.PNG "Maze Creation Window")

![StepOne](images/create_maze/step1_a.PNG)


Step 2: Define the dimensions of the whole maze and set the dimension of the units used in this maze. Than click ***Create***.

![Maze Dimensions](images/create_maze/step1_b.PNG "Defining Dimensions")

**A restriction:** Currently your are not allowed to change the dimensions after adding Units!

Step 3: Create a Unit prefab. Therefor, another assistent has been created. Get access to it through clicking the '''Create Unit''' Button. See the Documentation for the [Unit Creator](). After creating a Unit it gets automaticaly referenced to the workflow.
    If you already have an prefab representing a Unit, just drag it to the Unit prefab Object slot. 

![Unit selection](images/create_maze/step2_a.png "Unit selection")

Step 3: Now with a Unit selected you can put Units to the Grid within the Editor Scene View.

![Unit selection](images/create_maze/step3_a.PNG "Unit selection")

Left Click while moving the mouse over the grid, ***Adds*** Units to the Grid.

![Unit selection](images/create_maze/step3_b.PNG "Unit selection")

Step 4: Choose Unit which need to connect connected to a hallway.

![Unit selection](images/create_maze/step4_a.PNG "Unit selection")

Click ***Remove Walls*** and the adjacent walls of a unit got removed.
**Do not remove walls manually (except the one you need to get an entrance)! It could cause issues with the export function since open or closed walls are not encoded correctly!**


![Unit selection](images/create_maze/step4_b.PNG "Unit selection") 
![Unit selection](images/create_maze/step4_c.PNG "Unit selection")


Step 5: Click ***Save Prefab*** to get a _Save to file_ dialog to select the directory within the asset database.

# Create a path

An additional feature is the opportunity to pre-define a way through the maze. Use the ***Edit Paths*** option within the workflow.

![Unit selection](images/create_maze/path0_a.PNG "Unit selection")

After clicking the **Add new Path** option. You got a new Path component on your maze. 
Now select units for your path by left clicking units containing the green box showing a valid next element for a path. 
![Unit selection](images/create_maze/path1_a.PNG "Unit selection")

**A restriction:** your are not allowed to remove Units after paths have been created!

**Don't forget to save your prefab!**

# Use a Maze

1. Just Drag and drop the Prefab of a Maze to the Scene
2. From a Script, call:
```cs
void Start(){
    var maze = FindObjectOfType<beMobileMaze>();
    maze.MazeUnitEventOccured += OnMazeUnitEvent;
}

private void OnMazeUnitEvent(MazeUnitEvent unitEvent)
```
to get access to the Events published by the Maze during the runtime.

3. Process the Event 
