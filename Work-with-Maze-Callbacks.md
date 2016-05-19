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
