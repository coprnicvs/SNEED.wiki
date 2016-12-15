# Welcome to the SNEED  wiki!

SNEED is basically a Unity3D extension, implementing a toolbox for spatial navigation experiments in virtual reality.

<img src="https://raw.githubusercontent.com/wiki/xfleckx/SNEED/images/aMazeSchema.png" width="250">
<img src="https://raw.githubusercontent.com/wiki/xfleckx/SNEED/images/viewHallway.png" width="250">

Using the SNEED Editor in your [[project |Project Setup]].

Hands on [[creating a maze |Create a Maze]].

[[Any Suggestions on new features |Feature Requests]]?

# Features

* Create homogeneous rectangular mazes without coding
* create paths within mazes for defining ways for your experiments
* modify your mazes visually 
* export the structure of a maze for usage in analytics scripts 
* define Object Pools grouping 3D assets for use within experiments

# Known issues and limitations

Lighting the using baked and realtime lights might reveal the structure of your maze by showing the edges of a Unit.
Since the units are made of separated meshes parented to their units the edges will be shown.

<img src="https://raw.githubusercontent.com/wiki/xfleckx/SNEED/images/lightingIssue.png" width="250">
 


# NO WARRANTIES

This project is and will stay in beta status. Since this was intended as a tool for a specific use case of a research lab and part of a master thesis, the maintainer of this project cannot give any warranty about features and bugfixes.
Anyways, feel free to test the project and if you found something potentially confounding your experiment, ask the maintainer for help. :)  

If you want a specific feature but are not able to build it yourself, feel free to ask the project owner. 
The feature will become part of the project so the research community can access it. 

# Contributing

Contributions and feedback are very welcome! 
Please use the github workflow, meaning pull requests and especially the ticket system!

**Design considerations:**

Components created with this extensions are considered to be used by scientists with mostly other backgrounds than programming.
So, consider to create simple top level calls for each component. See the [[Use a Maze]] introduction. 
So, each component could be used in a simple procedural style. 

# Learning

The project makes heavily use of Editor Extensions for Unity3D.

To Contribute see the following tutorials as introduction:
[Tuts Plus Grid Editor](http://code.tutsplus.com/tutorials/how-to-add-your-own-tools-to-unitys-editor--active-10047 "Simple Grid Editor")

[Tuts Plus Procedural Content](http://code.tutsplus.com/tutorials/procedural-asset-management-in-unity--active-10245 "Create Procedural Content")