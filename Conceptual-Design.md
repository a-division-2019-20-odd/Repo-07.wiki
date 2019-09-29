
# Problem Definition
Design an Automatic Paper Bag making machine which is User friendly, Compact & light weighted in nature, which should indicate the process completion with a LED alert. It should cost less than Rs.5000. Aesthetically good paper bags that should carry at least 100 g of weight.Staples should not be used. The machine should first sense the inserted paper,layer the papers, fold the bottom and store the furnished bags. Additionally, the machine should finish the process with an alert when machine runs out of paper.

Inputs and Outputs of the system

|INPUT|OUTPUT|
|---|---|
|Electricity|Paper bags |
|Paper |LED alert for process completion|
|   |Alert when machine runs out of paper|

![](https://github.com/a-division-2019-20-odd/Repo-07/blob/master/BLACK%20BOX.jpg)

Functions of the subsystem
1.	Accept the paper inserted
2.	Fold the paper
3.	Alert on the completion of process
4.	Store the paper bags
5.	Alert when machine runs out of paper

# User Interaction- System Behavior

|**User-interaction**|**System behavior**|
|----------------|---------------|
|Turn on         |Gets activated      |
|                |Alerts to feed in paper|
|Inserts paper|Intake of paper|
| |Transfer to next junction|
||Folding of paper|
||Alert for process completion|
||Stores paper bag| 

# Functions Tree
![](https://github.com/a-division-2019-20-odd/Repo-07/blob/master/finction.PNG?raw=true)


## Glass box

![glass box](https://github.com/a-division-2019-20-odd/Repo-07/blob/master/GLASS%20BOX.jpg)

Morphological chart

|Functions|Mean 1|Mean 2|Mean 3|
|---|---|---|---|
|Paper Insertion|Conveyor Belt|
|Crafting|Stitching|Glue|Interlocking|
|Alert|Led|Sound|

## Concept 1
![](https://github.com/a-division-2019-20-odd/Repo-07/blob/master/New%20Doc%202019-09-29%2017.34.55_1.jpg?raw=true)

### FUNCTIONS:
1. Layering is done by folding 
2. Use conveyor belts
3. Layered paper folded to make the bag
4. Slider to shift paper bag into the press
5. Bag dispatches into collector 
6. Layering is semi-automatic
7. Controlled timing of glue nozzles  