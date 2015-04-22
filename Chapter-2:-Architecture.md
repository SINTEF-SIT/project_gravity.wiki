The application is divided into 4 different modules: mobile, watch, controller, and resources. This diagram shows the dependencies:

![Module dependencies](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/module_dependencies.png)

As you can see in the diagram above, both the phone and the watch have access to the same classes, but for the watch, it's main advantage is mainly the Constants and POJO's classes. In that way, we get a standardised sensor data system for both the phone and watch

## 2.1 Mobile

This module includes all Android related code to build the phone application. It consists of three Activities, namely MainActivity, AdvancedActivity, and WizardMain, and two android Services, MainService and WearDataReceiver. (See AndroidManifest.xml for more details). All components pertaining to the phone application will be discussed in this chapter. We'll start with the MainService class.

### 2.1.1 MainService

This service is automatically stared at boot and is always running, therefore it is the part of the application that connects everything together. The service listens for falls detected, handles the core logic of alarm states and notifications. 

#### 2.1.1.1 Notification
The default notification is a persistent notification with a small icon and the simple text "Detecting". Once a fall i detected, the notification text changes to "Waiting to send alarm…" and a progress line is added to show the remaining time before an alarm is sent. The user can click on the notification in this state, which will start the application and allow the user to turn the alarm off. The notification text will also change if the alarm has been sent or cancelled, but will always return to it's default state after 5 seconds. 

#### 2.1.1.2 Notification/Alarm States
The following image, represents the different alarm states that the application is in.

![State](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/state.png)


In the MainService class you can find the following enum that represents the different states:

    public enum TimerState {
        PENDING, TIMER_RUNNING, TIMER_CANCELLED, ALARM_SENT,
    }

#### 2.1.1.3 Fall Detection Response

Whenever a fall is detected by the algorithm, an EventType.FALL_DETECTED is posted to the EventBus. Any part of the app can respond to this event in the way they want, but at this point in the implementation, only the MainService explicitly listens for that EventType. When the service receives an EventType.FALL_DETECTED, it changes state, as seen in the state diagram, which in turn updates the notification and starts the alarm logic. A new EventType.START_ALARM is posted to the EventBus, which notifies mobile and wear components that handles the alarm views.

We have some constants that handles the time aspect of the alarm:

    /* This is the amount of seconds that the alarm waits from the time a 
     * fall is detected to the alarm is sent. This allows for the user to stop any 
     * false alarms */
    private final int seconds = 60;

    /* Thousand milliseconds = one second */
    private final int second = 1000;

    /* Smoother progress bar */
    private final int resolution_multiplier = 4;

    /* Progress bar max amount */
    private final int max = seconds * resolution_multiplier;

    /* The amount the for loop sleeps between each iteration, updating the 
     * progress bar */
     * private final int resolution_second = second / resolution_multiplier;

    /* Frequency the service updates the timer on other alarm views, showing 
     * progress. This allows the whole timer system in the application to be 
     * synchronised, even on the watch. */
    private final int update_frequency = resolution_multiplier * 4;

The user is allowed to turn off the alarm within 60 seconds. After the 60 seconds, a caretaker and a next of kin will be notified. In our current implementation, only the next of kin is contacted, calling the person with speaker turned on. This code is found in AlarmFragment.

#### 2.1.1.4 Broader sensor support for devices

The service also creates a [WakeLock](http://developer.android.com/reference/android/os/PowerManager.WakeLock.html) that will force the device to stay on at the level that was requested when the wake lock was created. The service then listens for Intent.ACTION_SCREEN_OFF (events created by the Android system each time the screen has turned off), and restarts the phones sensor manager. This has been proven helpful on a few devices, including the Samsung Galaxy Note 3. See ["Getting Android Sensor Events While The Screen is Off"](http://nosemaj.org/android-persistent-sensors) for more information.

#### 2.1.1.5 BootReceiver

This is not part of the service, but it starts the service when it receives an Intent with action: "android.intent.action.BOOT_COMPLETED". (See AndroidManifest.xml in the mobile module)

### 2.1.2 MainActivity

This is the main activity for the application, hence the name. It is the activity that is visible in the phones application drawer. It will only show the AlarmFragments content, though the layout will vary if you are in "Advanced Mode".

#### 2.1.2.1 AlarmFragment

The AlarmFragment is the only content that should be visible to the end user in our current implementation. The idea is that the user never actually uses the application, other than in case of a fall. These are the two states that the user sees, either no alarm, or an alarm is about to go off:

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_no_alarm.png | height = 400px ]]
[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_alarm_progress.png | height = 400px ]]

For future development, we think that  some sort of history or an activity log would greatly benefit the user. The user would then be able to see when alarms has gone off, an if the next of kin or caretaker has been notified or are on their way to help.

#### 2.1.2.2 AlarmView

We've created a simple custom View that incorporates an Alarm Timer and handles click events. The default colors used in our implementation have been selected with color blindness in mind.
If you wish to add this view to your Activity, all you have to do is create a new AlarmView instance using:

    AlarmView alarmView = new AlarmView(Activity activity, int layout_id);

You need to pass the activity because we run some operations in the ui thread. 
The layout id need to reference a xml layout resource. The root layout needs to be a FrameLayout, and include three important views:

    TextView with id <item type="id" name="alarm_text"/>
    sintef.android.controller.utils.DonutProgress with id <item type="id" name="alarm_progress"/>
    View with id <item type="id" name="alarm_progress_background"/>

Once you have created the AlarmView, you can add it to the Activity using

    setContentView(alarmView);

There are three main methods for operating the alarm view. You have to call the methods yourself, and the meanings are self explanatory:

    alarmView.startAlarm();
    alarmView.stopAlarm();
    alarmView.setAlarmProgress(int progress);

You can also add tow custom listeners, the first is called StopListener:

    alarmView.setOnStopListener(new AlarmView.StopListener() {
        public void onStop() {
            // STOP WHAT YOU WANT
        }
    });

the second is called AlarmListener:

    alarmView.setOnAlarmListener(new AlarmView.OnAlarmListener() {
        @Override
        public void onAlarm() {
            // DO WHAT YOU WANT IN RESPONSE TO AN ALARM
        }
    });

#### 2.1.2.3 Enabling Advanced Mode

You can enable Advanced Mode by clicking on the background **7 times in a row**. (This is the same way as other unlocking methods used by Google.) You enter the Advanced menu or disable Advanced Mode by clicking on the on the overflow menu in the top right corner, and choosing the desired action.

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_enabling_advanced_mode.png | height = 400px ]]
[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_menu_with_advanced_mode.png | height = 400px ]]

[See 2.1.4 Advanced Mode for more details](#214-advanced-mode)

### 2.1.3 Wizard

The WizardMain activity will open when the user starts the application for the first time. This wizard will help the user understand the concept and how the application works. It uses a ViewPager to show different Fragments as pages. 
The fragment system used is customised for our wizard. We've created an abstract class called WizardTemplate which does some boilerplate code for us. Each of the wizard fragments needs to extend WizardTemplate and implement it's own init method.

    public abstract void init();

When you have extended WizardTemplate and added logic inside the init() function. You create the fragment using the method found in WizardTemplate called newInstance:

    protected static <T extends WizardTemplate> T newInstance(Class<T> clazz, int resId, int position);

As some of the pages are only designed in XML and does not need any additional logic, we've created a Fragment called WizardXMLOnly which only needs the resource of a XML layout. It's instantiated in this manner:

    Fragment fragment = WizardXMLOnly.newInstance(WizardXMLOnly.class, R.layout.YOUR_XML_FILE_NAME, position);

### 2.1.4 Advanced Mode

In Advanced Mode you're able to debug many things like, the retrieval of sensor data, change algorithms, change thresholds, record sensor data, turn alarm on or off, and force start the alarm. This mode has been very useful in both testing and developing the application. 

#### 2.1.4.1 Graph

All connected sensors will be shown in the graph with their SensorSession id. More on the sensor system in 3.3.1. You can zoom in, zoom out and reset zoom.

#### 2.1.4.2 Thresholds

In this view you can change the algorithm used for fall detection. You can change thresholds for the different parts of the algorithm as well.

For future development, there should be a better system to include these algorithms and thresholds in this menu. Only the relevant thresholds should be shown to the selected algorithm. Much of the current implementation is hard coded, which is not good code.

#### [2.1.4.3 Recording and Record History](https://github.com/iverasp/project_gravity/wiki/3.1.4.3-Recording)

## 2.2 Wear

The watch application is simple in that it does not interact that much with the user, does not run any algorithm and does not communicate with anything but the phone.

### 2.2.1 The lifecycle of the watch application

The app installs itself as a service and runs in the background where it does the following procedures:

- Collect sensor events and store in circular buffer
- Sends the buffer to the phone when the phone asks for it
- Starts a view showing a button and a countdown when an alarm is triggered, mirroring the active interface on the phone
    - If the users presses the button the alarm shuts off
    - The countdown is synchronized with the phone
    - If the user presses the button on the phone the view is discarded

### 2.2.2 Connection

The connection between the phone and the watch utilizes the Bluetooth Low Energy (BLE) stack and the appropriate Android API functions.

The communication consists of both Messages and Data Items. __DataItem__ is used to encapsulate sensor events when sending them from the watch to the phone. For other communication needs (starting and stopping the alarm, changing modes etc) simple [messages](https://developer.android.com/reference/com/google/android/gms/wearable/MessageApi.html) are used.

- Messages are used for starting and stopping events such as the alarm and triggering the watch to send its buffer to the phone.
- Data Items are used to encapsulate and send the buffer

### 2.2.3 Defined messages

The following messages are used to control the remote events on the phone or watch

- _START_MEASUREMENT:_ Triggers the watch to start collecting sensor events
- _STOP_MEASUREMENT_: Trigger the watch to stop collecting sensor events
- _MODE_PULL:_ Sets the watch to only send sensor events when asked for it
- _MODE_PUSH:_ Sets the watch to continuously send sensor events
- _START_PUSH:_ Used in conjuncture with MODE_PUSH and triggers the watch to send its sensor event buffer
- _START_ALARM:_ Starts the alarm view on the watch
- _STOP_ALARM:_ Stops the alarm on the phone and watch
- _ALARM_PROGRESS:_ Updates the progress of the countdown for the alarm. Used to synchronize the progress of the countdown with the one on the phone

### 2.2.4 Testing modes

The app is designed to primarily store the sensor events in a buffer and only send them when the phone says it needs them. However, for testing purposes and shortage of time, the watch is now sending sensor event data continuously without interaction with the phone.

### 2.2.5 AlarmView
[See 2.1.2.2 AlarmView in mobile module](#2122-alarmview)

### 2.2.6 Sensor handling

The wear app has two modes of operation, Push or Pull.

#### 2.2.6.1 Push mode

In this mode the watch continuously sends it's sensor events to the phone. This mode was intended to only be used for development.

To set the watch to this mode set __ClientPaths.MODE_DEFAULT__ to __ClientPaths.MODE_PUSH__.

#### 2.2.6.2 Pull mode

In this mode the watch will store it's sensor events in a FIFO buffer. When the phone sends a command to retrieve the buffer, the watch will send it to the phone.

This mode was intended to be used to decrease battery consumption on the watch and phone by only utilizing the Bluetooth stack when necessary. It will only work with algorithms that bases a fall by prioritizing the sensor events on the phone and accompany those with the sensor events on the watch when a fall is suspected.

To set the watch to this mode set __ClientPaths.MODE_DEFAULT__ to __ClientPaths.MODE_PULL__.

The watch will send its buffer each time it receives a message defined by __ClientPaths.START_PUSH__. This can be triggered by getting an instance of the __RemoteSensorManager__ and triggering its __getBuffer()__ method.

    RemoteSensorManager.getInstance().getBuffer();

#### 2.2.6.3 Buffer

The buffer used with pull mode is an [Apache Commons CircularFifoBuffer](https://commons.apache.org/proper/commons-collections/javadocs/api-3.2.1/org/apache/commons/collections/buffer/CircularFifoBuffer.html). The buffer is of set size and should be tuned to work with the needs of the algorithm. As of now it is set to contain approximately three seconds worth of sensor events.

### 2.2.7 Battery

As discussed above the battery consumption should decrease if the app is used with the pull mode instead of the push mode.

## 2.3 Controller

This is a simplified sequence diagram for the Controller module. Each component will be explained further in this section.

![Controller System](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/sequence_sensor_data.png)

In short, the controller module does the following:

- Handle incoming sensor data
- Pack sensor data in reasonable sized packets, and sends them at a fixed rate to the algorithm
- Run the algorithm on each pack it receives
- Notify the MainService for any falls detected

For the longer version, read on.

### 2.3.1 Sensor System
Sensor data is not delivered consistently from the Android framework on the HTC One m8 while the screen is turned off. We were able to create a successful hack that restarts the sensor manager when the screen is  turned off. This helped for some of the other devices, including Samsung Note 3. Samsung Galaxy S3 was the most stable device that we had access to at the time of this project. For the watch part, both devices are stable recording sensor data from the system, even if the screen is turned off.

**[Connect a sensor](https://github.com/iverasp/project_gravity/wiki/Connect-a-sensor)**

### 2.3.2 Package system

### 2.3.3 Algorithm
#Algorithm structure
The algorithms needs to implement the interface AlgorithmInterface, which contains the method isFall(long id, SensorAlgorithmPack pack). The id is the current time in milliseconds and the pack is a collection of sensor data the algorithm is going to work with. The algorithms are called in the onEvent method in the AlgorithmMain class when a package is received. 

##How to add algorithms
Add the algorithm class in the enum AlgorithmsToChoose. To add an enum called all you would write it like this:

    All(new PatternRecognitionPhone(), new PatternRecognitionWatch());

new PatternRecognitionPhone() and new PatternRecognitionWatch() are the algorithms that will run if you choose the All enum in onEvent(). 

To choose which algorithm to run, you have to set the algorithmChoice object in onEvent() to the enum corresponding to the algorithm(s) you wish to run.
If you wish to run all algorithms you would for example write it like this:

    AlgorithmsToChoose algorithmChoice = AlgorithmsToChoose.All; 

#Algorithms
The algorithm is threshold based and calculates based on the data we receive from the magnetic field, rotation vector and the accelerometer. The data we get from the phone is the main part of the algorithm becauase the phone is more reliable than the watch.

##Thresholds

###Phone
Total acceleration = 11
Vertical acceleration = 9
verical/total = 0.5

Pre impact = 1.5
impact = 1.5
post imapct = 6

###Watch
Impact = 30
Fall duration = 170
Post-impact = 20

##Phone threshold algorithm
The phone algorithm receives input data as a SensorAlgorithmPack and begins by unpacking it.

###How it works
The phone algorithm calculates total acceleration in all directions and vertical acceleration. If both are over a certain threshold we compare the two to see how much of the acceleration that is vertical.

###Usage
    isFall(double x, double y, double tetaY, double z, double tetaZ);

Takes in the x, y and z acceleration and the angle of the phone in the z and y axis, and returns a boolean value of whether the values of the two formulas are over the threshold.

    isPhoneVertical(double priorAngle, double postAngle);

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

##Phone Pattern recognition
The pattern recognition algorithm on the phone is divided into three parts. The pre impact-, impact- and post impact algorithm.
The pattern recognition starts by finding the global maxima and the three phases are divided based on that point.
###Pre impact
This phase is up to the maxima. It checks whether there has been a substantial increase in acceleration up to the maxima or not. It this is true, it indicates a sudden increase in acceleration which might indicate a fall.

	preImpactPattern(accelerometerData, index, iterations,maxAcceleration);

###Impact
This is from the maxima and a few measurements after. It checks whether there has been a decrease in acceleration from the maxima within a few measurements. If this is true, it indicates a sudden decrease in acceleration after the maxima. That would happen if you fall.

	impactPattern(accelerometerData, index, iterations,maxAcceleration);

###Post fall
This calculates from after the impact algorithm and at least 20 measurements after it. It calculates the average acceleration after the impact has occured. If you have been victim to a serious fall you would probably lie fairly still afterwards which means your average acceleration the next second would be low. However, if you are walking or running you will have a high average acceleration the second after the impact.

	postImpactPattern(accelerometerData, index+iterations);



##Watch threshold algorithm
###How it works
The algorithm gets a list of acceleration data from the watch in all directions. This should be atleast 20 readings at the time to get a reliable result. It calculates the sum of the accelerations and checks if they are over a certain threshold, and gives a boolean value based on this.

###Usage
You call the isFall(long id, SensorAlgorithmPack pack) method to use the algorithm, and it returns a true or false value based on the formula and thresholds.

    isFall(long id, SensorAlgorithmPack pack);

isFall unpacks the SensorAlgorithmPack into a list of sensor data and calls the method thresholdAlgorithmWatch method, like this:

    thresholdAlgorithmWatch(List<LinearAccelerationData> sensors);

The only other method in the threshold algorithm class is the 

    fallIndex(List<LinearAccelerationData> sensors, int startList);

method, which takes in the accelerometer data and starting position in the list, and then calculates the fall index based on the formula below. It works the same way as in pattern recognition, except it does not check where there could be a fall.

##Watch pattern recognition algorithm
###How it works
The algorithm gets a list of values for the acceleration of the watch in all directions in a span of atleast 50 readings, and calculates whether the sum of the accelerations are over a certain threshold. If the sum is over a certain threshold, it will return true, to say that this was a fall, and false if it was under the threshold that is considered the minimum for it to be a fall. 

###Usage
To use the algorithm for the watch, you call the isFall method and you need to input an ID as a long and a SensorAlgorithmPack, which consist of sensor data, like this:

    isFall(long id, SensorAlgorithmPack pack);

isFall unpacks the data, and sends them into the patternRecognition method like this:

    patternRecognition(List<AccelerometerData> sensors);

It returns a boolean value, and the list should have atleast 50 elements to get a good and consistent result.


The other methods that make this algorithm is fallIndex(...) and stillPattern:

`fallIndex(List<AccelerometerData> sensors, int startList);`

`stillPattern(List<AccelerometerData> sensors, int startList);`

You give them a list of acceleration data from the watch, where the list consist of elements with X, Y and Z values for the acceleration. The "startList" parameter indicates where to start in the list, it is allways 1 in the "fallIndex" method, while it is the point where the fall is detected + 10 in the "stillPattern" method. This is to not just check the fall again right after it was registered, and only check the readings after the fall was finnished. The fallIndex-method returns a FallIndexValues-object that is described below, while the stillPattern-method returns a double. Both methods are private, and is used to determine if there was a fall in the "patternRecognition" method, by checking the acceleration values against the thresholds.

The FallIndexValues consist of a constructor and two getter-methods. The constructor sets up the values fallData (double) and startIndex (int). fallData is the value of the fall that is measured against the thresholds, while the startIndex is the starting point of the stillPattern-method. The constructor:

`FallIndexValues(double fallData, int startIndex)`

Takes in the double fallData and the int startIndex, and assigns them to the private fields so you can get the values with the getters:

`getStartIndex()`

`getFallData()`

Used to get the values where they are needed in the patternRecognition-method.

##Formula
Fall Index:
\begin{equation}
FI_i = \sqrt{\sum_{k=x,y,z} \sum_{i-j}^i ((A_k)\_i - (A_k)_{i-1})^2}
\end{equation}

## 2.4 Resources