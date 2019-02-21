## Prioritized Objectives

1. Digging of Sample

2. Storing of Sample

3. Easy to use

4.  Portability

## Weightage Table

| S.No | Objective     | Wieghtage      |  
|------|---------------|----------------|
|  1   |  Digging      |       9         |
|  2   |  Storing      |       7         |
|  3   |  Easy to use  |       6         |
|  4   | Portability   |        4        |



## PUGH Chart📈

|  Objectives   |   Weightage |Design 1  |  Design 2  | Design 3   |  Design 4  |
|---------------|-------------|------------|------------|-------------|-----------|
|  Digging      |       9      |      ++      |    +         | datum          |    0       |
|  Storing      |       7     |      ++     |       +      |  datum         |    -       |
|  Easy to use  |        6    |     +       |      ++       |    datum       |     -       |
|  Portable     |        4     |   ++         |     0        |     datum      |     +       |
|  +Score       |             |      7      |       4      |     datum      |      1     |
|  -Score       |             |      0      |      0       |     datum      |     2      |
| Total Score   |             |     42       |      22       |     datum      |      -9      |




## Justification for PUGH chart ⚖️

|Design no.|Objectives|Score Given|Justification|
|----------|---------|------------|-------------|
|1.        |Digging  |      ++      |   this concept has more capability than datum as it can dig more precisely and does not cause any problem to terrain where the bot is standing          |
|          | Storing |      ++      |   Storing is easy but in datum it collects falling sample which is not very effective          |
|          |Easy to use |    +    |   user interface is same but extra functions need to be added for this concept          |
|          |Portability |    +     |   track helps in easy scaling of any given terrain          |
|2.        |Digging  |            |   Can dig out sample easily         |
|          |Storing  |            |    The bucket acts as storage reducing the need of storage conatiner        |
|          |Easy to use|          |    Attention only be needed to make sure that there is not much tension on rack and pinion         |
|          |Portability|          |  Wheels allow for easy movement but restricts the movement of bot on uneven terrain |         
|4.        |Digging    |    0      |      The claw helps in excavating but small sample size  really limits the digging ability     |
|          |Storing    |     -     |  as the claw is not so effective sample on the way might be lost      |
|          |Easy to use|     -     |   Not easy to use because the claw requires very precise instructions for proper functioning.        |
|          |Portability|     +     |   Cylinders help in easy movement.        |


# SELECTED DESIGN 🏅

As per the score of the PUGH Chart, the selected design is design no. 1




## CLUSTERING OF SUB-FUNCTION AND FUNCTIONS INTO SUBSYSTEM IN GLASS BOX/FUNCTIONAL TREE


![modifed glass box](https://user-images.githubusercontent.com/46970618/52916753-92ac5300-3309-11e9-8693-eef3818dd060.png)




## Functional Tree Vs Component Hierarchy


### Functional Tree

   <p align="center"><img src="https://github.com/h-division-2018-2019-even/Repo-14/blob/master/Screenshot%20(8).png"></p>


### Component Hierarchy

   ![component hierracy](https://user-images.githubusercontent.com/46970618/53155722-a85c9980-35e3-11e9-860b-5f2c39f08e75.png)
       

## List of subsystems

| S.No. | Name of the subsystem  |
|-------|------------------------|
|    1   |  Command Interface    |
|  2   |    Obstacle detection |
|  3   |    Digging           |
|  4     |   Storing and Moisture detection  |

## Interaction Between the Subsystem

### Command Interface

| Command Interface |     | Obstacle Detection | Digging | Storing  and Moisture Detection |
|----------------|----------|-------|--------|---------|
|                |  Material |    0 |  0  |  1 | 
|                |  Data   |   1  |   1 | 1  |
|                |  Energy |   1   |  1  | 1 | 
|                | Spatial |  1 | 1| 1 | 

**Justification**: When the bot is moving it has no energy interaction with obstacle and moisture detection as it only senses and sends back message therefore data interaction is present. As the bot uses sensors to detect obstacle and moisture of the soil or material hence it has material interaction but no spatial interaction. When the bot is moving it needs energy to dig and store the soil or material therefore both energy and material interaction is involved. The user needs to give commands as to where and when to excavate so data interaction is also present. The material is collected in a storage which involves spatial interaction.




### Obstacle Detection

| Obstacle Detection |     | Command Interface | Digging | Storing  and Moisture detection| 
|----------------|----------|-------|--------|---------|
|                |  Material |  0 |  0  |  0 |  
|                |  Data   |  1 |  0 | 0  |
|                |  Energy |  1 |  1  | 1 | 
|                | Spatial |  1 | 0 | 0 | 

**Justification** :When the bot is moving it has no energy interaction with obstacle detection as it only senses and sends back message therefore data interaction is present. As the bot uses sensors to detect obstacle. Only when the user gets the message that there is no obstacle data interaction is involved. Energy to dig and store the soil/material therefore both energy and material interaction is involved. The user needs to give commands as to where and when to excavate so data interaction is also present. The material is collected in a storage which involves spatial interaction.


### Digging

| Digging |     | Command Interface | Obstacle Detection| Storing and Moisture Detection |
|----------------|----------|-------|--------|---------|
|                |  Material | 0 | 0 |  1 |  
|                |  Data   |  1 | 0 | 1 | 
|                |  Energy | 1 | 1 | 1 | 
|                | Spatial | 1 | 1 | 1 | 

**Justification**: When the bot is moving it has no energy interaction with obstacle  mas it only senses and sends back message therefore data interaction is present. As the bot uses sensors to detect obstacle and  hence it has material interaction but no spatial interaction. When the bot is moving it needs energy to dig and store the soil or material therefore both energy and material interaction is involved. The user needs to give commands as to where and when to excavate so data interaction is also present. The material is collected in a storage which involves spatial interaction.



### Storing and Moisture detection  

| Storing and moisture detection |     | Command Interface | Obstacle Detection| Digging |
|----------------|----------|-------|--------|---------|
|                |  Material | 0 | 0 |  1 |   
|                |  Data   | 1 | 0 | 1 |
|                |  Energy | 1 | 1 | 1 | 
|                | Spatial | 1 | 1 | 1 | 

Justification: **For storing**: When the bot is moving it needs energy to store the sample therefore both energy and sample interaction is involved.

**For moisture detection**:When bot starts working our capacitive sensor turns on and starts detecting moisture content in soil sample. 


