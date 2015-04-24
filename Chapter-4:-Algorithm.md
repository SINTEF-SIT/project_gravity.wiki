## 4.1 Algorithm structure

The algorithms needs to implement the interface Algorithm, which contains the method isFall(long id, SensorAlgorithmPack pack). The id is the current time in milliseconds and the pack is a collection of sensor data the algorithm is going to work with. The algorithms are called in the onEvent method in the AlgorithmMain class when a package is received. 

### 4.1.1 How to add algorithms
Add your new algorithm class to the enum AlgorithmsToChoose. To add an enum called for example "NewAlgorithmEnum" using an algorithm class named NewAlgorithmClass, you write this:

    NewAlgorithmEnum(new NewAlgorithmClass());

You have now attached the algorithm in the class NewAlgorithmClass to the enum NewAlgorithmEnum.  

If you want to run NewAlgorithmClass, you have to set the algorithmChoice object in the onEvent() method in AlgorithmMain to the enum corresponding to the algorithm(s) you wish to run. 

If you wish to run NewAlgorithmClass you set the algorithmChoice object to the enum like this:

    AlgorithmsToChoose algorithmChoice = AlgorithmsToChoose.NewAlgorithmEnum;


## 4.2 Algorithms

The algorithm is threshold based and calculates based on the data we receive from the magnetic field, rotation vector and the accelerometer. The data we get from the phone is the main part of the algorithm becauase the phone is more reliable than the watch.

### 4.2.1 Phone threshold algorithm

The phone algorithm receives input data as a SensorAlgorithmPack and begins by unpacking it.

#### 4.2.1.1 How it works

The phone algorithm calculates total acceleration in all directions and vertical acceleration. If both are over a certain threshold we compare the two to see how much of the acceleration that is vertical.

##### 4.2.1.1.1 Formulas

Basic Total Acceleration:

![Basic Total Acceleration equation](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/equation_AT.gif)

Vertical Acceleration:

![Vertical Acceleration equation](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/equation_AV.gif)


#### 4.2.1.2 Usage

    isFall(double x, double y, double tetaY, double z, double tetaZ);

Takes in the x, y and z acceleration and the angle of the phone in the z and y axis, and returns a boolean value of whether the values of the two formulas are over the threshold.
This is the main fall detection method in the phone threshold algorithm. All the methods mentioned underneath is used by isFall() and compared to their thresholds.

    verticalComparedToTotal(double vertical, double total);

Takes in the vertical and total acceleration, and returns the ratio between the vertical and the total acceleration as a double value.

    accelerationTotal(double x, double y, double z);

Takes in the acceleration in the x, y and z axis and returns the total acceleration as a double value.

    verticalAcceleration(double x, double y, double tetaY, double z, double tetaZ);

Takes in the x, y and z acceleration and the angle of the phone in the z and y axis, and returns the vertical acceleration as a double value. To see how the angle of the phone is computed, see [the android documentation for sensor data.](http://developer.android.com/reference/android/hardware/SensorManager.html#getOrientation%28float[],%20float[]%29)

These methods does only check one reading at a time, so if you are checking data for more than one point, you have to set it up in a loop.

### 4.2.2 Phone Pattern recognition

#### 4.2.2.1 How it works
The idea behind the pattern recognition algorithm is that it should return false on several ADL's that the phone threshold algorithm will think is a fall. therefore, the first thing the pattern recognition algorithm does is call the isFall() method of phoneThreshold to see whether it might be a fall first.
 
The pattern recognition algorithm on the phone is divided into three parts. The pre impact-, impact- and post impact algorithm.
The pattern recognition starts by finding the global maxima and the three phases are divided based on that point. The isFall() method of the patternRecognitionPhone is the main method of the algorithm and calls the other three algorithms which check upon their respective patterns.

Here is a picture of the different fall phases:
[[http://i.imgur.com/MKV5tMd.png | height = 400px ]]

#### 4.2.2.2 Formula
All acceleration calculations the pattern recognition algorithm does is calculated using the total acceleration formula: 
![Basic Total Acceleration equation](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/equation_AT.gif)

#### 4.2.2.3 Pre impact

This phase is up to the maxima. It checks whether there has been a substantial increase in acceleration up to the maxima or not by starting at the maxima and iterating 5 measuremnts backwards in time. if there is a point that is low enough compared to the maxima it indicates a sudden increase in acceleration which might indicate a fall.

	preImpactPattern(accelerometerData, index, iterations,maxAcceleration);

#### 4.2.2.4 Impact

This is from the maxima and a few measurements after. It checks whether there has been a decrease in acceleration from the maxima and five measurements after it. If there is a point where the difference between the maxima and the point after is large enough, it indicates a sudden decrease in acceleration after the maxima which would happen if you fall.

	impactPattern(accelerometerData, index, iterations,maxAcceleration);

#### 4.2.2.5 Post fall

This calculates from after the impact algorithm and at least 20 measurements after it. It calculates the average  total acceleration after the impact has occured. If you have been victim to a serious fall you would probably lie fairly still afterwards which means your average acceleration the next second would be low. However, if you are walking or running you will have a high average acceleration the second after the impact.

	postImpactPattern(accelerometerData, index+iterations);



### 4.2.3 Watch threshold algorithm

#### 4.2.3.1 How it works

The algorithm gets a list of acceleration data from the watch in all directions. This should be atleast 20 readings at the time to get a reliable result. It calculates the sum of the accelerations and checks if they are over a certain threshold, and gives a boolean value based on this.

##### 4.2.3.1.1 Formula
Fall Index:

![Fall Index equation](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/equation_FIi.gif)


#### 4.2.3.2 Usage

You call the isFall(long id, SensorAlgorithmPack pack) method to use the algorithm, and it returns a true or false value based on the formula and thresholds.

    isFall(long id, SensorAlgorithmPack pack);

isFall unpacks the SensorAlgorithmPack into a list of sensor data and calls the method thresholdAlgorithmWatch method, like this:

    thresholdAlgorithmWatch(List<LinearAccelerationData> sensors);

The only other method in the threshold algorithm class is the 

    fallIndex(List<LinearAccelerationData> sensors, int startList);

method, which takes in the accelerometer data and starting position in the list, and then calculates the fall index based on the formula below. It works the same way as in pattern recognition, except it does not check where there could be a fall.

### 4.2.4 Watch pattern recognition algorithm

#### 4.2.4.1 How it works

The algorithm gets a list of values for the acceleration of the watch in all directions in a span of atleast 50 readings, and calculates whether the sum of the accelerations are over a certain threshold. If the sum is over a certain threshold, it will return true, to say that this was a fall, and false if it was under the threshold that is considered the minimum for it to be a fall. 


##### 4.2.4.1.1 Formula
[see 4.2.3.1.1 Formula](#42311-formula)

#### 4.2.4.2 Usage
To use the algorithm for the watch, you call the isFall method and you need to input an ID as a long and a SensorAlgorithmPack, which consist of sensor data, like this:

    isFall(long id, SensorAlgorithmPack pack);

isFall unpacks the data, and sends them into the patternRecognition method like this:

    patternRecognition(List<AccelerometerData> sensors);

It returns a boolean value, and the list should have atleast 50 elements to get a good and consistent result.

The other methods that make this algorithm is fallIndex(...) and stillPattern:

`fallIndex(List<AccelerometerData> sensors, int startList);`

`stillPattern(List<AccelerometerData> sensors, int startList);`

You give them a list of acceleration data from the watch, where the list consist of elements with X, Y and Z values for the acceleration. The "startList" parameter indicates where to start in the list, it is allways 1 in the "fallIndex" method, while it is the point where the fall is detected + 10 in the "stillPattern" method. This is to not just check the fall again right after it was registered, and only check the readings after the fall was finnished. The fallIndex-method returns a FallIndexValues-object that is described below, while the stillPattern-method returns a double. Both methods are private, and is used to determine if there was a fall in the "patternRecognition" method, by checking the acceleration values against the thresholds. The point of where the fall is ending is the index of the list of accelerometerdata when the acceleration in one point subtracted by the acceleration in the reading before to the power of 2 is lower than the Fall duration threshold, this is calculated in the falIndex() method.

![Fall Index equation](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/activity_pattern_watch.png)

isFall() calls patternRecognition(), which calls fallIndex(), and if fallIndex() returns a value higher than the impact threshold, it calls stillPattern(). If stillPattern() returns a lower value than the post impact threshold, the algorithm returns true.

The FallIndexValues-class consist of a constructor and two getter-methods. The constructor sets up the values fallData (double) and startIndex (int). fallData is the value of the fall that is measured against the thresholds, while the startIndex is the starting point of the stillPattern-method. The constructor:

`FallIndexValues(double fallData, int startIndex)`

Takes in the double fallData and the int startIndex, and assigns them to the private fields so you can get the values with the getters:

`getStartIndex()`

`getFallData()`

Used to get the values where they are needed in the patternRecognition-method.

### 4.2.5 Thresholds

#### 4.2.5.1 Phone

Threshold based
* Total acceleration = 11
* Vertical acceleration = 9
* verical/total = 0.5

Pattern recognition
* Pre impact = 1.5
* impact = 1.5
* post imapct = 6

#### 4.2.5.2 Watch

* Impact = 30
* Fall duration = 170
* Post-impact = 20
