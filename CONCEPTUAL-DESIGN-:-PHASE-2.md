# > CONCEPTUAL DESIGN : PHASE 2

## > Objectives:

* Attractive
* Safe
* Easy to use
* All terrain movable
* Hit target as far as possible(Range)

## > Weightage:<br>
|objective | weightage|
|----------|----------|
|Attractive|   9       |
|Safe      |    8      | 
|Easy to use|   6      |
|All terrain movable| 5  |
|Range|1|

## > Conceptual ideas
### Design 1:
![](https://user-images.githubusercontent.com/42498312/45364079-d8484f80-b5f6-11e8-97ee-94b3e2472479.jpg)<br>
### Design 2:
![](https://user-images.githubusercontent.com/42498312/45364149-04fc6700-b5f7-11e8-8962-8bd7c95ccf29.jpg)<br>
### Design 3:
![](https://user-images.githubusercontent.com/42498312/45364205-265d5300-b5f7-11e8-8564-a575f9bb2a2c.jpg)<br>
### Design 4:
![](https://user-images.githubusercontent.com/42498312/45364238-42f98b00-b5f7-11e8-9408-d114820f4153.jpg)<br>

## > PUGH CHART:
|Objective  | Design idea 1 | Design idea 2 |Design idea 3 | Design idea 4|
|-----------|---------------|---------------|--------------|--------------|
|Attractive|DATUM|-|-|-|
|Safe|DATUM|+|0|+|
| Easy to use|DATUM|+|-|+|
| All terrain movable|DATUM|-|0|0|
|Range|DATUM|-|0|0|
|+ve|0|14|0|14|
|-ve|0|15|15|9|
|Total|0|-1|-15|5|

## > Justification:
## Attractive<br>
| Design |Score |Justification| 
|--------|------|-------------|
|Design 2|-| Hexa legs are ascetically pleasing when compared to wheels| 
|Design 3|-| Hexa legs are ascetically pleasing when compared to caterpillar tracks|
|Design 4|-|  Hexa legs are ascetically pleasing when compared to TASS caterpillar tracks|
 
## Safe:<br>
| Design |Score |Justification| 
|--------|------|-------------|
| Design 2|+| Due to more closed and confined system ,spring system in times of failure is more safe  |
|Design 3|0| As both comprise of a open system , in times of failure they are both are dangerous|
| Design 4|+|Due to more closed and confined system ,DC motor system in times of failure is more safe| 

## Easy to use:<br>
| Design |Score |Justification| 
|--------|------|-------------|
| Design 2|+| The spring system just needs simple preparation when compared to crossbow |
| Design 3| -|The catapult system is more complex as it needs various preparation|
| Design 4|+ |The DC motor similar to spring system need very less preparation |

## All terrain movable:<br>
| Design |Score |Justification| 
|--------|------|-------------|
| Design 2|-| Hexa legs give greater mobility as they can move over an obstacle ,while wheels roll over them|
| Design 3|0 |Hexa legs can move over obstacles|
| Design 4|0 |Hexa legs can hop over obstacles|

## Range:<br>
| Design |Score |Justification| 
|--------|------|-------------|
|Design 2|-| Doesn't have the capability to move for greater distance|
| Design 3|0| Has range same as crossbow to some extent|
| Design 4|0|Has range same as crossbow to some extent|

## > Clustering of Sub Systems.<br>
![](https://user-images.githubusercontent.com/42577634/45581693-7d497d80-b8c0-11e8-9123-99d9a2cc2526.png)<br>

## > List of subsystems:

* Electronics 
* Launching Unit
* Mobility

## > Identify interactions between sub system 

## 1. Electronics<br>

|Electronics |         | Launching Unit | Mobility |
|------------|---------|----------------|----------|
|            |Material |    0           |       0  |
|            |Data     |     1          |     1    |
|            |Energy   |      1          |      1    |
|            |Spatial arrangement|   0  |      1    |

## 2. Launching Unit<br>

|Launching Unit |         | Electronics | Mobility |
|---------------|---------|-------------|----------|
|            |Material |     0           |     0     |
|            |Data     |      1          |      0    |
|            |Energy   |      1          |     0     |
|            |Spatial arrangement|   0  |      0    |

## 3. Mobility<br>

| Mobility |         | Launching Unit |Electronics|
|----------|---------|----------------|-----------|
|            |Material |    0            |      0    |
|            |Data     |      0          |       1   |
|            |Energy   |       0         |     1     |
|            |Spatial arrangement|   0  |     0     |

## > Component Hierarchy<br>
![](https://user-images.githubusercontent.com/42577634/45581697-8b979980-b8c0-11e8-935b-2c123d46e443.png)







