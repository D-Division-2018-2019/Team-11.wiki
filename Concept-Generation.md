## >PROBLEM DEFINITION(V<sub>1.3</sub>):
### Design an attractive ,safe,easy to use missile launcher toy for an age group
### above 5 years which is all terrain movable and hits the target as far as
### possible.The budget of the bot should be about Rs 4000 and the weight
### of the bot shouldn't exceed 2.5kgs. The bot should have a service radius
### of about 10 mts and should have battery backup for 3hrs of work.It should
### have dimensions 15cm in length and 10cm in width and should be completed
### within a semester. The functionality of the missile launcher should be such
### that it should consecutively fire four rounds of cylindrical projectiles
### from ground to air  and  it should be manually loaded.The user should be
### able to steer the bot in all direction and control it using a smartphone.
### On firing the missiles the bot should make interactive sounds.


# > **Use Case Study.**

## > Table. 1 User actions vs System Action<br>
Functions:
### 1. Mobility:<br>

|User                                   | System                               |
|---------------------------------------|--------------------------------------|
|* Command is sent through controller   |* Sends signal(controller)            |
|                                       |* Recives signal(bot)                 |
|                                       |* Command is analysed                 | 
|                                       |* Mobility is attained through wheels | 

### 2. Launching: <br>

|User                                   | System                                                    |
|---------------------------------------|-----------------------------------------------------------|
|* Command is sent through controller   |* Sends signal(controller)                                 |
|                                       |* Receives signal(bot)                                     | 
|                                       |* Command is analysed                                      | 
|                                       |* launching process is initiated                           |
|                                       |* Launcher launches                                        |
|                                       |* Continuously supplies projectile for consecutive launches | 

### 3. Loading(projectile):<br>

|User                                   | System                 |
|---------------------------------------|------------------------|
|* Loads the projectile manually        |* Stores the projectile |
                                  
### 4. Loading(batteries):<br>

|User                                   | System                 |
|---------------------------------------|------------------------|
|* Loads the batteries manually         |* Stores the batteries  |

## > Use Case Diagram Representation <br>
![screenshot 9](https://user-images.githubusercontent.com/42497241/45311450-c14a2480-b546-11e8-9984-b56ca7a07614.jpg)
<br>
                                  

## > Table .2  List of inputs,outputs of system and represent black box model.<br>
 |                  Inputs                               |                 Outputs                   |
 |-------------------------------------------------------|-------------------------------------------|
 |1.  Electricity                                        | Mobility or Locomotion and Launching      |
 |2.  Projectile                                         | Projectile                                |
 |3.  Commands or Codes                                  |                                           |

![](https://user-images.githubusercontent.com/42498312/45348728-0d3fac80-b5cd-11e8-9012-e768c383d437.png)<br>
## > Table .3  List of functions of the system <br>
|                                                                                    |
|------------------------------------------------------------------------------------|
|1. Mobility or Locomotion                                                           |
|2. Launching                                                                        |
|3. Controlling                                                                      |
|4. Loading                                                                          |

## > Table .4 List of tasks associated with each of the functions<br>
|   Function 1                                                                       |
|------------------------------------------------------------------------------------|
|1. Battery                                                                          |
|2. Actuate Current                                                                  |
|3. Receive Signals                                                                  |
|4. Processing the Signal                                                            |
|5. Actuating Motor                                                                  |
|6. Rotating Wheel                                                                   |

![](https://user-images.githubusercontent.com/42547993/45310714-b2627280-b544-11e8-9d70-7e6ba31bdab8.jpg)<br>

## > Table .5 List of tasks associated with each of the functions<br>
|   Function 2                                                                       |
|------------------------------------------------------------------------------------|
|1. Battery                                                                          |
|2. Actuate Current                                                                  |
|3. Receive Signals                                                                  |
|4. Processing the Signal                                                            |
|5. Actuating Motor                                                                  |
|6. To launch Projectile                                                             |

![](https://user-images.githubusercontent.com/42497241/45310911-43394e00-b545-11e8-8dae-c1bbb9d15f82.jpg)<br>

## > Glass Box Representation of System.<br>
![glass](https://user-images.githubusercontent.com/42497241/45315193-56eab180-b551-11e8-9ae5-521b7528cdc3.jpg)<br>

## > Table .6 Morphological Chart.<br>
| Functions               |   Mean 1        |  Mean 2     | Mean 3        |Mean 4     |
|-------------------------|-----------------|-------------|---------------|-----------|
|1. Controlling           |Smartphone       | Joystick    |  Gesture      | Keyboard  |
|                         |                 |             |               |           |
|2. Locomotion/Mobility   | Wheels          | Caterpillar Track| Bug Leg  |TASS Triangular Caterpillar|
|                         |                 |                  |           |          |
|3. Launching of Projectile | Spring          | Cross Bow Mechanism    | DC Motor with processor | Air blower | 
|       |         |        |    |    |
|4. Loading of Projectile | Spring    |  Gravity   | Individual barrels  | Nut and Bolt |
|       |         |        |     |    |
|5. Communication        |WiFi| Bluetooth| RC | Internet|
|  |  |  | |  |
|6. Indication  | LEDs  | Speakers | Laser | Combination of all |

## > Feasible Solutions.<br>
### * Solution 1
![](https://user-images.githubusercontent.com/42498312/45364079-d8484f80-b5f6-11e8-97ee-94b3e2472479.jpg)<br>

* Locomotion- bug legs
* Launching- cross Bow mechanism
* Communication- Bluetooth
* Control- Smartphone
* Indication- Combination of laser,LEDs,Speakers.
* Loading- manual

### * Solution 2
![](https://user-images.githubusercontent.com/42498312/45364149-04fc6700-b5f7-11e8-8962-8bd7c95ccf29.jpg)<br>

* Locomotion-Wheels
* Launching- Spring
* Communication- Internet
* Control- Smartphone
* Indication- LEDs,Speakers.
* Loading- individual barrels 

### * Solution 3
![](https://user-images.githubusercontent.com/42498312/45364205-265d5300-b5f7-11e8-8564-a575f9bb2a2c.jpg)<br>

* Locomotion- Caterpillar Track
* Launching- Catapault mechanism
* Communication- WiFi
* Control- Smartphone
* Indication- Combination of laser,LEDs,Speakers. 
* Loading- individual systems


### * Solution 4
![](https://user-images.githubusercontent.com/42498312/45364238-42f98b00-b5f7-11e8-9408-d114820f4153.jpg)<br>

* Locomotion- TASS Caterpillar Track
* Launching- DC motor and projector
* Communication- WiFi
* Control- Smartphone
* Indication- LEDs,Speakers.
* Loading- Nut & Bolt






