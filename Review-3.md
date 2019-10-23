# *IDENTIFIED OBJECTIVES*

| Sl. No.| *Objectives* | 
|--------|----------------|
|  1.    | Semi-automatic | 
|  2.    | Safety         |               
|  3.    | Easy To Use    |               
|  4.    | Portability    |               
|  5.    | Cost           |       

# 1.Weightage:
        


| *Objectives* | *Weightage* |
|----------------|---------------|
| Semi-automatic |       9     |
| Safety         |       7     |
| Easy To Use    |       6     |
| Portability    |       4    |
| Cost           |       3     |


# *2. Pugh chart*

| *Objectives*  | *Design Idea 1* | *Design Idea 2* | *Design Idea 3*  | *Design Idea 4*  |
|-----------------|-----------------|----------------|--------------------|--------------------|
| Semi-automatic      |        ++       |     ++          |       Datum   |          -     |
|  Safety       |              + |             --  |       Datum  |             ++  |
| Easy To Use      |            --   |           +    |        Datum      |           +    |
|  Portabity  |            +   |          -     |         Datum |             --  |    
| Cost              |       --        |          ++     |      Datum       |        +       |
| +Score            |        30       |     34        |         Datum      |    27        |
| -Score             |           -14    |    -20           |        Datum|       -17        |
| Total              |           16    |         14      |              Datum |         10      |

# *3. Justification of Pugh chart*

| Design Idea No. | Objective |  Score given  | Justification |
|-----------------|-----------|---------------|---------------|   
|  *1.*         | Semi-automatic |      18     |    There is a paper roll which is  |
|                 | Safety  |               8 |   While the process completes in the machine there is no chance of physical damage   |
|                 | Easy To Use |            -12|  As the process completes in the machine there is no chance of physical Interaction               |
|                 | Portability |           4 |  As the size of machine is not small which makes less portable for the user               |
|                 | Cost        |            -10| As there is Conveyer Belt  and 3 Dc motors, the cost of production increases  |
|  *2.*        | Semi-automatic   |      18   |            |          
|                | Safety |              -16  | compared to design 3 this is not so safe as we have to handle it manually|
|                | Easy To Use |         6    | this is easy to use as there is no difficult mechanism is introduced|
|                | Portability |          -8  | this is not portable as it has to be fixed |
|                |   Cost      |            10| this machine is not expensive compared to design 3|
|  *3.*        | Semi-automatic  |         *  |      Datum          |          
|                | Safety |              *    |           Datum     |
|                | Easy To Use |          *   |                Datum|
|               | Portability |          *    |            Datum    |
|                | Cost        |         *    |            Datum    |
|  *4.*        | Semi-automatic   |         -9      |            |          
|                | Safety |         16              | this is safe to use as it is covered by metal sheet |
|                | Easy To Use |          6         |this is easy to use as there are no such difficult mechanisms   |
|               | Portability |            -8       | this machine is also fixed and not portable  |
|               | Cost        |           5         | this machine is a little expensive   |


# 4.Selected Design



## According to the scores given  to the conceptual designs in pugh chart, Design 1 is most appropriate for Paper Bag Making Machine

![Selected Design](https://github.com/a-division-2019-20-odd/Repo-06/blob/master/20191006_212839.jpeg)

# 5.Clustering of Subfunctions and functions in glass box/Function tree.




![](https://github.com/a-division-2019-20-odd/Repo-01/blob/master/Concept%20Architecture.png)




# 6.Identified List of Subsystems

| Sl.No.| Subsystem Name|
|-------|---------------|
|1| Folding And Applying Glue|
|2|Cutting And Punching|
|3|Conveyer |
|4| Storage|




# 7.System Interactions Details( For above subsystems)
 
Interaction Details:

## 1.Material Interaction: Some solid materials and other packing materials flow through one subsystem to another.

## 2.Energy Interaction:Some of energy interactions are acting between one subsystem and the other.( Electrical energy in the one subsystem is converted into mechanical energy where work is being done)

## 3.Data Interactions: Signals used between one subsystem to another will help in making of paper bag in a systematic way. However the signals of one subsystem are linked with each other.

## 4.Special Interactions: These are physical connections Between one subsystem to another that defines the whole Machine.

# 8.System Interaction details table(for all the subsystems)
 
 *Folding And Applying Glue*

| Interaction |     |   |  |
|-------------|----------|---------|------------|
| Energy interaction | Yes | No | No |
| Data interaction | Yes | No | No |
| Material interaction | Yes | Yes | No |
| Spatial interaction | Yes | Yes | No |
  
*Cutting And Punching* 

| Interaction |  |  |  |
|-------------|--------|---------|------------|
| Energy interaction | Yes | Yes | No |
| Data interaction | No | No | No |
| Material interaction | Yes | Yes | No |
| Spatial interaction | Yes | No | No | 

*Conveyer Belt*

| Interaction |  |  |  |
|-------------|--------|----------|------------|
| Energy interaction | Yes | Yes | No |
| Data interaction | No | No | Yes |
| Material interaction | Yes | Yes | No |
| Spatial interaction | Yes | Yes | No |

*Storage*

| Interaction |  |  | |
|-------------|--------|----------|---------|
| Energy interaction | Yes | Yes | No |
| Data interaction | Yes | No | No |
| Material interaction | No | No | Yes |
| Spatial interaction | No | No | No |










# 9. Functional Tree vs Component Hierarchy


![](https://github.com/a-division-2019-20-odd/Repo-01/blob/master/Screenshot%20(1).png)





![](https://github.com/a-division-2019-20-odd/Repo-01/blob/master/Screenshot%20(4).png)