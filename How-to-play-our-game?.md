Hello user, 
At first, you need to know that our game is based on our previous project- Graphs.
here's a link to Graphs project-

https://github.com/kokole130/ObjectOriented-Ex2

you can to read in short in "First, you need to know", about the base project.
to play our game, you have to run it via JAVA workspace, or via .jar file.
The game is include GUI and algorithms, that you can control Auto or Manual mode.


**in short, how to play ?**

Our game containes 23 difference maps, and in each map you got different number of robots, fruits and time of ending. 

Your characters: difference number of robot in each map.

Your goal is to eat fruits as many as possible, inorder to get highest score by eating them in limited time.

In the game you have two modes:
* Auto game - you choose only the map. after the choose- everything goes automatically, and get the best Score (grade) by the algorithms that we make at the class GrapgAlgo.
* Manual game - you choose the scenario, place the aliens, choose which alien to control and where he will move, and all of this by mouse click.

Here we will explain about the packages and the classes and the functions.

# GameClient Package:

## simplegameclient:

a very short and simple of the game without gui, using the GameServer API.


## MyGameGUI:

The Class MyGameGUI, that including the Manual gaming option

and a link to the Auto gaming option (that inside the class AutoGame).

the class using Thread, and including a constructors, and functions as startGame, run (Thread Override), updateRobots,

updateFruits, placing the robot using mouth listener in mouthPressed and action listen, scale for correcting the graph to the window, getNumOfRobots, moveRobots, AllRobotFree, initMinMax, drawFruit, drawRobots,

update(for double buffering),paint ,DrawEdges, DrawVertex, Getters and Setters.


## ClockThread: 

Writen inorder to count the time of the game and label it on the frame.


## AutoGame:

The class AutoGame is the Auto option class of the game.

the class including functions as startGame, run (Thread Override), firstplaceRobots, moveRobot and getNextNode.

this class uses MyGameGUI class as basis.

## KML_Logger:

KML is a file format used to display geographic data in an Earth browser such as Google Earth.

You can create KML files to pinpoint locations and add image overlays.

we make an option to make that file from the game, and locate the game in Google Earth.

# Elements:

## RobotInterface:

The interface RobotInterface, represent a character that init from Json file, in a String format.

the interface support at Robot list with ArrayList.


## Robot:

The class Robot represent a character of a robot.

The class implements the Interface, and realize all the functions.

in addition, Robot class have a constructor, update and draw function, getters and setters.


## FruitInterface:

The interface FruitInterface, represent an object that init from Json file, in a String format.

the interface support at Fruit list with ArrayList, and Getter for the Edge that the fruit on it.


## Fruit:

The class Fruit represent an object of a fruit(Apple or Banana).

The class implements the Interface, and realize all the functions.

in addition, Fruit class have a constructors, update and draw function, getEdge function, getters and setters.