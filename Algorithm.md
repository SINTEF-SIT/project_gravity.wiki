#Algorithms
The algorithm is threshold based and calculates based on the data we receive from the gyroscope and the accelerometer. The data we get from the phone is the main part of the algorithm becauase the phone is more reliable than the watch.

##Phone algorithm
The phone algorithm receives input data as lists of all the readings from the accelerometer and the gyroscope.

###How it works
The phone algorithm calculates total acceleration in all directions and vertical acceleration. If both are over a certain threshold we compare the two to see how much of the acceleration that is vertical. If that is over a given threshold, the algorithm checks if you are lying vertical and it calls the watch algorithm.

###Usage
The method phoneAlgorithm() in AlgorithmMain takes input as a list of acceleration data and a list gyroscope data. That is the main method for the algorithm because the phone is the main part of our algorithm. To calculate values and compare them PhoneAlgorithm() calls different methods from the class AlgorithmPhone.

    calculateAccelerations(double x, double y, double tetaY, double z, double tetaZ);

Takes in the x, y and z acceleration and the angle of the phone in the z and y axis, and returns a boolean value of whether the values of the two formulas are over the threshold.

    angleOfPhone(double priorAngle, double postAngle);

Takes in the angle before and after the fall, and returns true if the phone is horizontal compared to before, to indicate if the person is laying down now. It returns a boolean value

    verticalComparedToTotal(double vertical, double total);

Takes in the vertical and total acceleration, and returns the ratio between the vertical and the total acceleration as a double value.

    accelerationTotal(double x, double y, double z);

Takes in the acceleration in the x, y and z axis and returns the total acceleration as a double value.

    verticalAcceleration(double x, double y, double tetaY, double z, double tetaZ);

Takes in the x, y and z acceleration and the angle of the phone in the z and y axis, and returns the vertical acceleration as a double value.

These methods does only check one reading at a time, so if you are checking data for more than one point, you have to set it up in a loop.

    

###Formulas
Basic total acceleration:
   \begin{equation}
   \mid A_T\mid = \sqrt{\mid A_x \mid^2+\mid A_y \mid^2+\mid A_z \mid^2}

Vertical acceleration:
   \begin{equation}
   \mid A_v \mid = \mid A_x sin \Theta _z + A_y sin \Theta _y - A_z cos \Theta _y \cdot cos \Theta _z \mid

##Watch algorithm
###How it works
The algorithm gets a list of values for the acceleration of the clock in all directions in a span of atleast 20 readings, and calculates whether the sum of the accelerations are over a certain threshold. If the sum is over a certain threshold, it will return true, to say that this was a fall, and false if it was under the threshold that is considered the minimum for it to be a fall. 

###Usage
To use the algorithm for the watch, you call the patternRecogition method and you need to input a list of acceleration data from the [SensorData](https://github.com/iverasp/project_gravity/wiki/Connect-a-sensor), like this:

    patternRecognition(List<AccelerometerData> sensors);

The other methods that make this algorithm is two versions of fallIndex(...):

`fallIndex(List<AccelerometerData> sensors);`

`fallIndex(List<AccelerometerData> sensors, int numberOfCalculations);`

You give them a list of acceleration data from the watch, where the list consist of elements with X, Y and Z values for the acceleration. The "numberOfCalculations" in the second one is for the number of readings you are going to check, the least amount should be 20 for a reliable result, the first one checks all the data you give it. The methods give back a double value that is checked against the thresholds in "patternRecognition".



###Formula
Fall Index:
\begin{equation}
FI_i = \sqrt{\sum_{k=x,y,z} \sum_{i-j}^i ((A_k)\_i - (A_k)_{i-1})^2}
\end{equation}