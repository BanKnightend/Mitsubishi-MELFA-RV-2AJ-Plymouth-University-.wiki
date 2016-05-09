Here is the code for the arm in full:
'Set the speed to 20%
OVRD 100
'Turn the servo motors on
SERVO ON

'Declare the joint position variables
DEF POS Origin
DEF POS iBlock1
DEF POS iBlock2
DEF POS iBlock3
DEF POS iBlock4
DEF POS iBlock5
DEF POS rBlock5
DEF POS iBlock6
DEF POS iBlock7
DEF POS iBlock8
DEF POS iWall
DEF POS iWR
DEF POS fBlock1
DEF POS fBlock2
DEF POS fBlock3
DEF POS fBlock4
DEF POS fBlock5
DEF POS fBlock6
DEF POS fBlock7
DEF POS fBlock8
DEF POS fWall

'How far the arm will need to MVSe in Z direction to pick up block
dropOf = -50
delay = 0.2

'Set the origin at the current position of the arm
'Should be set lowered at iBlock1's location with open tool head
'Origin = P_CURR
'Blck = 18
'Adj = 10

''Define the positions of the variables from the origin
'iBlock1 = Origin
'
'iBlock2 = Origin
'iBlock2.X = (Origin.X + 66.5)
'iBlock7.B = 0
'
'iBlock3 = Origin
'iBlock3.X = (Origin.X + 125)
'iBlock3.Y = (Origin.Y + 1)
'
'iBlock4 = Origin
'iBlock4.X = (Origin.X + )
'iBlock4.Y = (Origin.Y + )
'
'iBlock5 = Origin
'iBlock5.X = (Origin.X + (4*Adj))
'iBlock5.Y = (Origin.Y - (8*Adj))
'
'iBlock6=Origin
'iBlock6.X = (Origin.X + (7*Adj))
'iBlock6.Y = (Origin.Y - (3*Adj))
'
'iBlock7 = Origin
'iBlock7.X = (Origin.X + (7*Adj))
'iBlock7.B = Angle
'
'iBlock8 = Origin
'iBlock8.X = (Origin.X + (7*Adj))
'iBlock8.Y = (Origin.Y - (6*Adj))
'iBlock7.B = Angle
'
'iWall = Origin
'iWall.X = (Origin.X + (7*Adj))
'iWall.Y = (Origin.Y - (4*Adj))
'iWall.Z = (Origin.Z - dropOf)
'
'iWR = Origin
'iWR.X = (Origin.X + (7*Adj))
'iWR.Y = (Origin.Y - (4*Adj))
'iWR.Z = (Origin.Z - dropOf)
'iWR.B = Angle
'
'fBlock1 = Origin
'fBlock1.X = (Origin.X + (15*Adj))
'
'fBlock2 = Origin
'fBlock2.X = (Origin.X + (15*Adj))
'fBlock2.Z = (Origin.Z + Blck)
'
'fBlock3 = Origin
'fBlock3.X = (Origin.X + (15*Adj))
'fBlock3.Y = (Origin.Y - (8*Adj))
'
'fBlock4 = Origin
'fBlock4.X = (Origin.X + (15*Adj))
'fBlock4.Y = (Origin.Y - (8*Adj))
'fBlock4.Z = (Origin.Z + Blck)
'
'fBlock5 = Origin
'fBlock5.X = (Origin.X + (19*Adj))
'fBlock5.Y = (Origin.Y - (8*Adj))
'
'fBlock6 = Origin
'fBlock6.X = (Origin.X + (19*Adj))
'fBlock6.Y = (Origin.Y - (8*Adj))
'fBlock6.Z = (Origin.Z + Blck)
'
'fBlock7 = Origin
'fBlock7.X = (Origin.X + (19*Adj))
'
'fBlock8 = Origin
'fBlock8.X = (Origin.X + (19*Adj))
'fBlock8.Z = (Origin.Z + Blck)
'
'fWall = Origin
'fWall.X = (Origin.X + (15*Adj))
'fWall.Y = (Origin.Y - (4*Adj))

'If offset doesn't work use preset definitions of points below

iBlock1 = (225,165,165,-90,180,0)
iBlock2 = (291.5,165,165,0,180,0)
iBlock3 = (350,164,165,-90,180,0)
iBlock4 = (290,116,165,-90,180,0)
iBlock5 = (350,100,165,-90,180,0)
rBlock5 = (350,100,165,0,180,0)
iBlock6 = (280,52,165,-90,180,0)
iBlock7 = (227,55,165,0,180,0)
iBlock8 = (321,55,165,0,180,0)
iWall = (290,55,215,-90,180,0)
iWR = (290,55,215,0,180,0)
fBlock1 = (224,-77,165,-90,180,0)
fBlock2 = (225,-77,183,-90,180,0)
fBlock3 = (348,-77,165,-90,180,0)
fBlock4 = (351,-77,183,-90,180,0)
fBlock5 = (350,-141,165,-90,180,0)
fBlock6 = (359,-140,183,-90,180,0)
fBlock7 = (223,-142,165,-90,180,0)
fBlock8 = (223,-142,183,-90,180,0)
fWall = (290,-77,215,-90,180,0)

'Pause the program (will continue for next line)
'HLT

'Calibrate with central block
HOPEN 1
DLY delay

MVS rBlock5, dropOf
DLY delay

MVS rBlock5
DLY delay

HCLOSE 1
DLY delay

HOPEN 1
DLY delay

MVS rBlock5, dropOf
DLY delay

MVS iBlock5, dropOf
DLY delay

MVS iBlock5
DLY delay

HCLOSE 1
DLY delay

HOPEN 1
DLY delay

MVS iBlock5, dropOf
DLY delay

MVS iWall
DLY delay

'Pause the program (will continue for next line)
'HLT

'MVSe to Block 1, pick it up and return to iWall
HOPEN 1
DLY delay

MVS iBlock1, dropOf
DLY delay

MVS iBlock1
DLY delay

HCLOSE 1
DLY delay

MVS iBlock1, dropOf
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock1, place Block 1 and return to fWall
MVS fBlock1, dropOf
DLY delay

MVS fBlock1
DLY delay

HOPEN 1
DLY delay

MVS fBlock1, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'Rotate 90, MVSe to Block 2, pick it up, return to iWall
HOPEN 1
DLY delay

MVS iWR
DLY delay

MVS iBlock2, dropOf
DLY delay

MVS iBlock2
DLY delay

HCLOSE 1
DLY delay

MVS iBlock2, dropOf
DLY delay

MVS iWR
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock2, place Block 2 and return to fWall
MVS fBlock2, dropOf
DLY delay

MVS fBlock2
DLY delay

HOPEN 1
DLY delay

MVS fBlock2, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'MVSe to Block 3, pick it up and return to iWall
HOPEN 1
DLY delay

MVS iBlock3, dropOf
DLY delay

MVS iBlock3
DLY delay

HCLOSE 1
DLY delay

MVS iBlock3, dropOf
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock3, place Block 3 and return to fWall
MVS fBlock3, dropOf
DLY delay

MVS fBlock3
DLY delay

HOPEN 1
DLY delay

MVS fBlock3, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'MVSe to Block 4, pick it up and return to iWall
HOPEN 1
DLY delay

MVS iBlock4, dropOf
DLY delay

MVS iBlock4
DLY delay

HCLOSE 1
DLY delay

MVS iBlock4, dropOf
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock4, place Block 4 and return to fWall
MVS fBlock4, dropOf
DLY delay

MVS fBlock4
DLY delay

HOPEN 1
DLY delay

MVS fBlock4, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'MVSe to Block 5, pick it up and return to iWall
HOPEN 1
DLY delay

MVS iBlock5, dropOf
DLY delay

MVS iBlock5
DLY delay

HCLOSE 1
DLY delay

MVS iBlock5, dropOf
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock5, place Block 5 and return to fWall
MVS fBlock5, dropOf
DLY delay

MVS fBlock5
DLY delay

HOPEN 1
DLY delay

MVS fBlock5, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'MVSe to Block 6, pick it up and return to iWall
HOPEN 1
DLY delay

MVS iBlock6, dropOf
DLY delay

MVS iBlock6
DLY delay

HCLOSE 1
DLY delay

MVS iBlock6, dropOf
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock6, place Block 6 and return to fWall
MVS fBlock6, dropOf
DLY delay

MVS fBlock6
DLY delay

HOPEN 1
DLY delay

MVS fBlock6, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'Rotate 90, MVSe to Block 7, pick it up, return to iWall
HOPEN 1
DLY delay

MVS iWR
DLY delay

MVS iBlock7, dropOf
DLY delay

MVS iBlock7
DLY delay

HCLOSE 1
DLY delay

MVS iBlock7, dropOf
DLY delay

MVS iWR
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock7, place Block 7 and return to fWall
MVS fBlock7, dropOf
DLY delay

MVS fBlock7
DLY delay

HOPEN 1
DLY delay

MVS fBlock7, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay


'Rotate 90, MVSe to Block 8, pick it up, return to iWall
HOPEN 1
DLY delay

MVS iWR
DLY delay

MVS iBlock8, dropOf
DLY delay

MVS iBlock8
DLY delay

HCLOSE 1
DLY delay

MVS iBlock8, dropOf
DLY delay

MVS iWR
DLY delay

MVS iWall
DLY delay

'MVSe from iWall to fWall
MVS fWall
DLY delay

'MVSe to fBlock8, place Block 8 and return to fWall
MVS fBlock8, dropOf
DLY delay

MVS fBlock8
DLY delay

HOPEN 1
DLY delay

MVS fBlock8, dropOf
DLY delay

MVS fWall
DLY delay

'MVSe from fWall to iWall
MVS iWall
DLY delay

'Turn the servo motors off
SERVO OFF
'End the program
END
