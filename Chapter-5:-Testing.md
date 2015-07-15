## 5.1 Non-physical testing

### 5.1.1 Software testing
There are some basic unit tests implemented. They mostly cover the algorithms. The tests consists of running the algorithms with manually generated sensor values, which always will return either true or false.

There are some integration test cases, which simulates: sensor data coming from the sensor, going through the bus, evaluation by the algorithm, and returning true or false to the bus.

### 5.1.2 User testing
The user testing that has been done are acceptance testing with the customer, and usability testing with a group of test persons.

## 5.2 Physical testing
The physical testing was done as a series of tests where different cases were tested to see how the system responded.  
### 5.2.1 Test cases
The cases that were used for the project consisted of two types of cases. The two types were fall cases and Activities of daily living cases (ADL). For the fall cases some sort of fall was performed to hopefully trigger the alarm. For the ADLs a daily activity was performed hopefully not triggering the alarm.

The test cases were:

| Case name/number   | 1. Normal fall                                               |   
|--------------------|-----------------------------------------------------------|
| Type of fall       | Forward, broken                                           |   
| Additional details | Faint fall forward, flexed knees with knee flexioned |  
| Expected result    | Fall detected, alarm triggered, deactivation screen view  | 

| Case name/number   | 2. Falling backwards                                           |
|--------------------|----------------------------------------------------------------|
| Type of fall       | Backwards, broken                                              |
| Additional details | Faint fall backwards with a round back and knee flexioned |
| Expected result    | Fall detected, alarm triggered, deactivation screen view       |

| Case name/number   | 3. Step down from platform                               |
|--------------------|----------------------------------------------------------|
| Type of fall       | Forward                                                  |
| Additional details | #F2: Step down from platform                             |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 4. Falling backwards, failing to sit down                             |
|--------------------|-----------------------------------------------------------------------|
| Type of fall       | Backwards, unbroken                                                   |
| Additional details | Backward sitting-on-empty on the floor, no arm use, no step back |
| Expected result    | Fall detected, alarm triggered, deactivation screen view              |

| Case name/number   | 5. Falling sideways to wall, clock-side                  |
|--------------------|----------------------------------------------------------|
| Type of fall       | Backwards, unbroken                                      |
| Additional details | Side fall to the left landing at the base of a wall |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 6. Falling sideways to wall, away from clock-side          |
|--------------------|------------------------------------------------------------|
| Type of fall       | sideways, away from clock-side                             |
| Additional details | Side fall to the right landing at the base of a wall |
| Expected result    | Fall detected, alarm triggered, deactivation screen view   |

| Case name/number   | 7. Falling from a sitting position                         |
|--------------------|------------------------------------------------------------|
| Type of fall       | Sideways                                                   |
| Additional details | Falling of a chair: sitting on edge and slipping off |
| Expected result    | Fall detected, alarm triggered, deactivation screen view   |

| Case name/number   | 8. Self tripping                                         |
|--------------------|----------------------------------------------------------|
| Type of fall       | Forward                                                  |
| Additional details | Walking and self-trip                               |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 9. Falling backwards against wall                        |
|--------------------|----------------------------------------------------------|
| Type of fall       | Backwards                                                |
| Additional details | Backward fall at the base of a wall                      |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 10. Falling left                                         |
|--------------------|----------------------------------------------------------|
| Type of fall       | Sideways, broken                                         |
| Additional details | Faint fall left with knee flexioned                      |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 11. Falling backwards/left                               |
|--------------------|----------------------------------------------------------|
| Type of fall       | backwards, broken                                        |
| Additional details | Fall backwards and turn to the left side                 |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 12. Falling and standing up immediately                            |
|--------------------|--------------------------------------------------------------------|
| Type of fall       | forward                                                            |
| Additional details | The person has stood up, and does not need assistance getting help |
| Expected result    | Fall detected, alarm triggered, deactivation screen view           |

| Case name/number   | 14. Falling backwards/right                              |
|--------------------|----------------------------------------------------------|
| Type of fall       | backwards, broken                                        |
| Additional details | Fall backwards and turn to the right side                |
| Expected result    | Fall detected, alarm triggered, deactivation screen view |

| Case name/number   | 15. Sitting down without falling                                 |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Sit down slowly                                                  |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 16. Sitting down quickly                                         |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Sitting down                                                     |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 17.Walking without falling                                       |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Walking quickly for about 10 meters                              |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 18. Running without falling                                      |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Jogging about 10 meters                                          |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 19. Turning around/changing direction                            |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Quickly turn 360 degrees (or more)                               |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 20. Falling while talking on the phone                           |
|--------------------|------------------------------------------------------------------|
| Type of fall       | Sideways                                                         |
| Additional details | Phone in hand                                                    |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 21. Crouching and tieing shoes                                   |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Tying shoes (going on the knees to do so)                        |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 22. Elevator                                                     |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Riding an elevator from the 5th floor to 0 and back              |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |

| Case name/number   | 23. Stairs                                                       |
|--------------------|------------------------------------------------------------------|
| Type of fall       | No fall                                                          |
| Additional details | Going down and up stairs (around 10 steps)                       |
| Expected result    | Fall not detected, alarm not set off, call screen not activated. |


### 5.2.2 Test results

Currently we have run the tests with 3 different subjects with ages/weights/heights as below

| Age              | Weight  (kg)   | Height |
|------------------|------------|------|
| 22 | 75       | 185   |
| 26    | 80       | 185   |
| 32    | 63       | 170   |

Each one of them performed 3 attempts for each test case. The falls and adls were done as illustrated in the video section.

The sensor data for the tests has been recorded for the 2 last subjects and can be found in the directory [fallData](https://github.com/SINTEF-SIT/project_gravity/tree/master/fallData)

### 5.2.3 Analysis and graphs

The recording of sensor data is described in [2.3.3 Recording and Record History](https://github.com/iverasp/project_gravity/wiki/Chapter-2:-User-Guide#233-recording-and-record-history).
The “jsonParserFallData” class in the server reads a json-file, and prints out Total acceleration and Vertical acceleration for the phone. This is printed out sequentially, with dividers between different types of values. “.” Are changed to “,” for better Excel interpretation. If there is watch data available, it gets printed after the phone values.
Since the files contains timestamps of both algorithm evaluations and of sensor data readings, it’s possible to check exactly what sensor reading caused a fall to be detected. However, we did this manually by looking directly on the graphs maxima.
Eksample of a graph: (Test case 1)
[[http://i.imgur.com/MKV5tMd.png | height = 400px ]]
The Y-axis is m/s^2   and  The X-axis is the sequential number of the sensor reading. The standard frequency of sensor recordings is 25Hz


### 5.2.4 Videos

Most of the test cases used was filmed and published on youtube.
The jump before each fall is done to mark the beginning of a test case.

[![Test cases](http://img.youtube.com/vi/akkzaAUSc6I/0.jpg)](http://www.youtube.com/watch?v=akkzaAUSc6I)