## 4.1 Non-physical testing

### 4.1.1 Software testing
There are some basic unit tests implemented. They mostly cover the algorithms. The tests consists of running the algorithms with manualy generated sensor values, which always will return either true or false.

There are some integration test cases, which simulates: sensor data comming from the sensor, going through the bus, evaluation by the algorithm, and returning true or false to the bus.

### 4.1.2 User testing
The user testing that has been done are acceptance testing with the customer, and usability testing with a group of test persons.

## 4.2 Physical testing

### 4.2.1 Test cases

### 4.2.2 Test results

### 4.2.3 Analysis and graphs
The recording of sensor data is described in 2.1.3.4.
The “jsonParserFallData” class in the server reads a json-file, and prints out Total acceleration and Vertical acceleration for the phone. This is printed out sequentially, with dividers between different types of values. “.” Are changed to “,” for better Excel interpretation. If there is watch data available, it gets printed after the phone values.
Since the files contains timestamps of both algorithm evaluations and of sensor data readings, it’s possible to check exactly what sensor reading caused a fall to be detected. However, we did this manually by looking directly on the graphs maxima.
Eksample of a graph: (Test case 1)
[[http://i.imgur.com/MKV5tMd.png | height = 400px ]]
The Y-axis is m/s^2   and  The X-axis is the sequential number of the sensor reading. The standard frequency of sensor recordings is 25Hz


### 4.2.4 Videos

Most of the test cases used was filmed and published on youtube.
The jump before each fall is done to mark the beginning of a test case.

[![Test cases](http://img.youtube.com/vi/akkzaAUSc6I/0.jpg)](http://www.youtube.com/watch?v=akkzaAUSc6I)
