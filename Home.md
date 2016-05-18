ROCO217 MITSIBUSHI ARM CONTROL

We were tasked with controlling  the Mitsubishi robotic arm to move Lego bricks from one state to another. Here is the first state that the Lego is placed:
Then they must end up here:
We did this by programming it using the PC control in RoboExplorer. There are some basic commands that are very simple to use so this was where we started. 
Each piece of code should start by turning the servos on with a set speed this is done with the following code:
Ovrid 30
SERVO ON
As well as this, for safety, the code should conclude with turning the servos off:
SERVO OFF
From there the movement of the arm can begin. The simplest way to this is with the MOV command.
This has one variable and that is the location which you would like to move the arm as a position matrix. In order to do this the position matrix also needs to he defined in the following format: [X,Y,Z,A,B,C]. All this together is shown in the following code: 
OVRD 30
SERVO ON
DEF P1
P1 = [50,50,50,0,180]
MOV P1
SERVO OFF

Another way to move the arm is with the MVS command. This makes the arm travel in a straight line to the position vector and also has the ability to change the Z axis with a variable. This will come in very useful when picking up the Lego blocks as the Z axis can be used to pick up the block by a set amount and then return to that position. 
This is shown in the following code:
OVRD 30
SERVO ON
DEF P1
P1 = [50,50,50,0,180]
MVS P1, -50
SERVO OFF

With just these simple commands the task can be completed. Each of the position vectors of the blocks and there final state positions are then stored. By placing the arm in teach mode, each of these positions can be recorded from the PC control program and then copied into the position matrix’s of the code. 
Finally the code was formed using these position matrix’s, and the code explained previously, shown below:
	X	Y	Z	A	B	C
iBlock1	200	165	165	-90	180	0
iBlock2	270	165	165	0	180	0
iBlock3	330	165	165	-90	180	0
iBlock4	280	120	165	-90	180	0
iBlock5	330	100	165	-90	180	0
iBlock6	250	55	165	-90	180	0
iBlock7	210	55	166	0	180	0
iBlock8	299	55	166	0	180	0
iWall	272	57	210	-90	180	0
fBlock1	207	-74	167	-90	180	0
fBlock2	208	-74	182	-90	180	0
fBlock3	334	-72	165	-90	180	0
fBlock4	332	-75	183	-90	180	0
fBlock5	336	-140	164	-90	180	0
fBlock6	335	-140	182	-90	180	0
fBlock7	221	-142	163	-90	180	0
fBlock8	210	-142	181	-90	180	0
fWall	276	-79	210	-90	180	0

The only problem with this is that if the position of the board changes by just a small amount all the position matrix’s are incorrect. For this reason some more advanced commands are needed.
A solution that was found for this was by using the Lego studs as a unit of consistent measuring from an origin. The origin is found by manually moving the arm to holding block 1 and saving the location of this block. All the other position values could then be calculated from this origin. The only thing more needed for this was an adjustment factor to go from how many studs the arm should move to a real world number of millimetres that the position matrix’s are measured in. The code from this is shown commented out at the top of the program. While testing this code we found it was quite fiddly to find the correct adjustment factor value as the product does not follow exactly consistent distances between the studs. 
Though this use of advanced code from adjusting variables looked like a good solution the simplest is sometimes the best. This was demonstrated with the second idea for calibration of the position vectors. This idea was simply to use the gripper of the arm to lightly grab a block in both the x and y direction and therefore force the whole board into the exactly position that the arm is working in. This worked exactly as planned and used code very similar to the simple MVS commands used previously.

A video showing our Mitsubishi RV-2AJ completing it's final task can be found here: https://www.youtube.com/watch?v=87hXQp7ZNxs