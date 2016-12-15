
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

# Events on Movement within the Maze

For several reasons it might be interesting to get informed whenever a entity (the player aka. subject) is moving from one Unit to another Unit within the Maze.

The Maze class provides an Event where a callback could be attached.

```cs

void Start(){
     maze.MazeUnitEventOccured += SomethingHappensWithinTheMaze;
}

// somewhere in your scripts

public void SomethingHappensWithinTheMaze(MazeUnitEvent evt)
{
        var currentUnit = evt.MazeUnit; // contains the MazeUnit reference of the unit which causes the event

        if (evt.MazeUnitEventType == MazeUnitEventType.Entering)
        {
             // do something
        }

        if (evt.MazeUnitEventType == MazeUnitEventType.Exiting)
        {
             // do something
        }
}

```

**Why should you use this?**

The each unit has a collision box which causes the Unity3D specific `OnTrigger...` events.
To avoid the necessity of attaching your logic to all events of all units this little abstractions is introduced.

# manipulate the maze structure at runtime