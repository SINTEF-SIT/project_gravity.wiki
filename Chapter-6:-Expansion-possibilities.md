#### Fuzzy logic

Fuzzy logic is an alternative to binary logic. In fuzzy logic the return values are between zero and one, compared to binary logic where the values are either zero or one. Fuzzy logic often has a truth table that handles partial truth. The strength of fuzzy logic is that the calculations does not have to return true or false, it would in this case return a probability of a fall.

A truth table has some kind of measurement in the x-axis, in this project it could be the acceleration from the phone. The y direction is values between zero and one. Then you make a graph which in our case would describe the probability of a fall based on the acceleration. Up to a certain amount the probability would be zero, then the probability will increase until it at some point is one. Usually one will have several tables like this. 

![Truth table](https://github.com/iverasp/project_gravity/blob/master/wiki_resources/truth_table_fuzzy.png)

The next step is to ''clip'' the table at the measured acceleration which give you a new table, often called a membership function. Then one combine all these membership functions into one table. Then you calculate the center of gravity on the graph. The probability of a fall at that point will decide whether it was a fall or not.

![Defuzzified table with center of gravity](https://github.com/iverasp/project_gravity/blob/master/wiki_resources/defuzzifiation.png)


###Machine learning (Artificial neural network)
Artificial neural networks(ANN) is inspired by biological neural networks. It often take in many input values that are unknown. The ANN then uses all these input values in approximate functions. These functions are the ''neurons'' and they are often interconnected. They are capable of machine learning because the ''neurons'' are able to adapt based on the input values it receives. In this project it can learn what is a fall and what is not by training on the sensordata from the devices and get input on what is a fall and what is not.

#### Adding sensors
See [2.4 How to Handle Sensor Data](https://github.com/iverasp/project_gravity/wiki/Chapter-2:-User-Guide#24-how-to-handle-sensor-data)

#### Adding algorithms
See [4.1.1 How to add algorithms](https://github.com/iverasp/project_gravity/wiki/Chapter-4:-Algorithm#411-how-to-add-algorithms)

#### Sensor pulling

##### Battery consumption considerations
Continuously pulling data from the sensors in real-time results in a battery life-time of no more than a couple of hours. To circumvent this problem we need to let the sensors accumulate the recorded sensor events without notifying the app for a set period of time.

The sensor events are stored in a hardware FIFO-stack. When the set latency runs out the stack reports its data through the HAL (Hardware abstraction layer), waking up the Soc (System on Chip, i.e. the main processor).

##### Report latency and event frequency
A higher report latency (greater amount of events stored in the FIFO-stack) results in the SoC being able to be in suspend mode for a greater amount of time, thus saving power. The maximum latency is determined by the size of the FIFO-stack and the requirements of the algorithm in use (how often it needs new sensor events).

As of now the decided report latency is 60 seconds and an event frequency of 50Hz. These figures are taken from "The Android Documentation on Batching" and from research into existing fall detection algorithms. Further real-life testing of the product needs to be carried out before we can argue that these are the correct figures for our situation. We also need to consult with our customer in order to confirm that this will lead to an acceptable product.