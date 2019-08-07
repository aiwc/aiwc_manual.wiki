[Previous Page - Section 3 - Development Guide (Python) (2/3)](AIWC-Development-Guide-Python-P2)
***

## Section 3 - Player Program Development Guide (Python)

> **In AI World Cup, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half. In case of AI Commentator and AI Reporter, the data sent are identical to the data sent to Team A.**

### 4) Robot Control Signal

In AI World Cup, the robots can move with two wheels attached on their sides ([2-2 Soccer Robot Dimensions](AIWC-Specifications-P2#2-soccer-robot)). The wheel control method ‘set_wheel()’ method can be called by the player program to request the simulation program to set the wheel velocities to desired values. As the input to the method, **a list of 10 float values should be provided**. **Each value corresponds to each robot’s left or right wheel’s velocity in m/s.**

<table>
  <tr>
    <td align="center" colspan="3"><b>Robot Control Signal List</b></td>
  </tr>
  <tr>
    <td align="center"><b>Index</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>[0]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of GK's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[1]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of GK's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[2]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[3]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[4]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[5]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D2's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[6]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[7]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[8]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[9]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F2's right wheel</td>
  </tr>
</table>

Once the wheel velocities are requested, the simulator program keeps the same wheel velocities until one of followings happens:

① The player program sends a new set of wheel velocities. In this case, the wheel velocities are updated accordingly.

② The game enters in special states such as [kick-off](AIWC-Rules-P5#7-kick-off), [corner kick](AIWC-Rules-P6#8-corner-kick), [penalty kick](AIWC-Rules-P7#9-penalty-kick) and [goal kick](AIWC-Rules-P8#10-goal-kick). In this case, the wheel velocities of all robots are set to zero. Then, the wheel velocities of the robot that is allowed to move in the state can be updated again when the special state begins. The wheel velocities of remaining robots can be updated again when the special state ends.

③ The robot is [sent out](AIWC-Rules-P9#12-robot-send-out) from the field. In this case, that robot’s wheel velocities are set to zero. The wheel velocities can be updated again when the robot returns to the field.

### 5) Commentate

An AI Commentator program can send a comment using method 'set_comment()'. The supervisor program will display recent 3 comments received from the AI Commentator program with timestamps attached. As the input, **the method takes a string.** For actual usage, please refer to [commentator_skeleton.py](https://github.com/aiwc/examples/blob/master/commentator_skeleton_py/commentator_skeleton.py).

### 6) Report

An AI Reporter program can submit a report using method 'set_report()'. At the end of the game, the supervisor will save the most recent report received from the AI Reporter in a text file. As the input, **the method takes an array of strings.** For actual usage, please refer to [reporter_skeleton.py](https://github.com/aiwc/examples/blob/master/reporter_skeleton_py/reporter_skeleton.py). Since only the most recent report is taken into account, the AI Reporter only needs to submit a report once when the game is finished even though you may submit as many as reports by using 'set_report()' method multiple times.

***
**END OF DOCUMENT**

[Return to AI World Cup Wiki Main Page](https://github.com/aiwc/test_world/wiki)