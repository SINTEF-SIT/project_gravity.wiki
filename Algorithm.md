#Algorithms

##Phone algorithm
###How it works
###Usage
###Formulas


##Watch algorithm
###How it works
The algorithm gets a list of values for the acceleration of the clock in all directions in a span of atleast 20 readings, and calculates whether the sum of the accelerations are over a certain threshold. If the sum is over a certain threshold, it will return true, to say that this was a fall, and false if it was under the threshold that is considered the minimum for it to be a fall. 

###Usage
To use the algorithm for the watch, you call the patternRecogition method and you need to input a list of acceleration data from the [SensorData](https://github.com/iverasp/project_gravity/wiki/Connect-a-sensor), like this:

    patternRecognition(List<AccelerometerData> sensors);


###Formula
Fall Index:
\begin{equation}
FI_i = \sqrt{\sum_{k=x,y,z} \sum_{i-j}^i ((A_k)\_i - (A_k)_{i-1})^2}
\end{equation}