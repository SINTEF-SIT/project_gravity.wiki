## Content:

###[2.1 Mobile](#21-mobile)

* **[2.1.1 MainService](#211-mainservice)**
* **[2.1.1.1 Notification](#2111-notification)**
* **[2.1.1.2 Notification/Alarm States](#2112-notification/alarmstates)**
* **[2.1.1.3 Fall Detection Response](#2113-fall-detection-response)**
* **[2.1.1.4 Broader Sensor Support](#2114-broader-sensor-support)**
* **[2.1.1.5 BootReceiver](#2115-bootreceiver)**
* **[2.1.2 MainActivity](#212-mainactivity)**
* **[2.1.2.1 AlarmFragment](#2121-alarmfragment)**
* **[2.1.2.2 AlarmView](#2122-alarmview)**
* **[2.1.2.3 Enable Advanced Mode](#2123-enable-advanced-mode)**
* **[2.1.3 Wizard](#213-wizard)**
* **[2.1.4 Advanced Mode](#214-advanced-mode)**
* **[2.1.4.1 Graph](#2141-graph)**
* **[2.1.4.2 Thresholds and Algorithms](#2142-thresholds-and-algorithms)**
* **[2.1.4.3 Recording and Record History](#2143-recording-and-record-history)**
* **[2.1.4.3.1 Sensor Receiving Server](#21431-sensor-receiving-server)**

###[2.2 Wear](#22-wear)

* **[2.2.1 Lifecycle](#221-lifecycle)**
* **[2.2.2 Connection](#222-connection)**
* **[2.2.3 Defined Messages](#223-defined-messages)**
* **[2.2.4 Testing Modes](#224-testing-modes)**
* **[2.2.5 AlarmView](#225-alarmview)**
* **[2.2.6 Sensor Handling](#226-sensor-handling)**
* **[2.2.6.1 Push Mode](#2261-push-mode)**
* **[2.2.6.2 Pull Mode](#2262-pull-mode)**
* **[2.2.6.3 Buffer](#2263-buffer)**
* **[2.2.7 Battery](#227-battery)**

### [2.3 Controller](#23-controller)

* **[2.3.1 Sensor System](#231-sensor-system)**
* **[2.3.1.1 SensorSession](#2311-sensorsession)**
* **[2.3.1.2 SensorData](#2312-sensordata)**
* **[2.3.1.3 Limitations in Android](#2313-limitations-in-android)**
* **[2.3.2 Package System](#232-package-system)**
* **[2.3.3 Algorithm](#233-algorithm)**

### [2.4 Resources](#24-resources)

-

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
The following image, represents the different alarm states that the application is in. Each time a cycle has ended (in the END state), it will start a new cycle after 5 seconds at the START state.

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

#### 2.1.1.4 Broader Sensor Support

Although sensor frequency is stable on Samsung Galaxy S3, there are many devices that are unstable. For this reason, the service also creates a [WakeLock](http://developer.android.com/reference/android/os/PowerManager.WakeLock.html) that will force the device to stay on at the level that was requested when the wake lock was created. The service then listens for Intent.ACTION_SCREEN_OFF (events created by the Android system each time the screen has turned off), and restarts the phones sensor manager. This has been proven helpful on a few devices, including the Samsung Galaxy Note 3. See ["Getting Android Sensor Events While The Screen is Off"](http://nosemaj.org/android-persistent-sensors) for more information. To our knowledge, this addition has no negative impact on devices where sensor frequency is already stable. 

#### 2.1.1.5 BootReceiver

This is not part of the service, but it starts the service when it receives an Intent with action: "android.intent.action.BOOT_COMPLETED". (See AndroidManifest.xml in the mobile module)

### 2.1.2 MainActivity

This is the main activity for the application, hence the name. It is the activity that is visible in the phones application drawer. It will only show the AlarmFragments content, though the layout will vary if you are in "Advanced Mode".

#### 2.1.2.1 AlarmFragment

The AlarmFragment is the only content that should be visible to the end user in our current implementation. The idea is that the user never actually uses the application, other than in case of a fall. The View is an AlarmView, and is made to show the two states that the user sees, either no alarm, or an alarm is about to go off:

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

#### 2.1.2.3 Enable Advanced Mode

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

#### 2.1.4.2 Thresholds and Algorithms

In this view you can change the algorithm used for fall detection. You can change thresholds for the different parts of the algorithm as well.

For future development, there should be a better system to include these algorithms and thresholds in this menu. Only the relevant thresholds should be shown to the selected algorithm.

#### 2.1.4.3 Recording and Record History

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_record.png | height = 400px ]]

The software supports recording of sensor data. This is found in the "record" tab under "advanced". 
The purpose of this is to analyze data from falls to optimize (or debug) the algorithms and/or thresholds.
The RecordFragment class records sensor data and evaluations from the algorithms. These objects are put in a json-file, and sent to a server.

When you press record, the alarm function is turned off and the RecordFragment class starts listening on the bus. When you are done recording you need to manually activate the alarm-function again. This is done with a slider in the upper right corner of the advanded tab.

The RecordFragment class listnes on the eventBus on two data types: RecordEventData and RecordAlgorithmData

RecordEventData is output from the currently running algorithm. It consist of calculations done within each algorithm. Each RecordEventData object consists of: 
1. SensorDataType. 
2. Value 
3. The current system time. 
Examples of types are: "Total acceleration" and "Vertical acceleration". The data is put on to the eventBus immidiately after the calculations are done

RecordAlgorithmData is whether an algorithm returned "true" or "false" on a specific set of sensor data. The RecordAlgorithmData contains: 1. ID - which is the system time when the algorithm began to evaluete the specific sensor data. 2: Name - which algorithm did the evaluation. 3: isFall - whether this data in this algorithm was considered a fall. 4: - The time of the evaluation.

Since the algorithms are connected in a chain, the "ID" field of the RecordAlgorithmData is used to follow a specific set of sensor data throughout the algorithms. If all the algorithms return "true" - it is considered a fall. If one algorithms returns "false" the set of sensor data is discarded - and no more algorithms will evaluate them.

The RecordFragment class sorts the RecordAlgorithmData on the "ID" field, this makes the process of following a set of algorithm calls easier.

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_recording.png | height = 400px ]]
[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_send_recording.png | height = 400px ]]

When you press the stop button in the record view, you are asked to fill out the fall case ID and the URL and port of the server you want to send to. When you click send a TCP connection is established, the json-file gets sent, and the connection is closed.
The last 10 recordings are stored locally and are able to be re-sent if needed. This is done in the "Record History" tab.

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_record_history.png | height = 400px ]]

##### 2.1.4.3.1 Sensor Receiving Server

A java server is developed to receive the sensor data. The server is kept in this repository: https://github.com/OleHalvor/GravityServer
The main purpose of the server is to store the sensor recordings to files. The server also contains a class for parsing the data.

The server listenes on a given port, and everything that comes in is saved to a .json file. The server also tries to retrieve the fall case ID from the json-file. The file is named after the fall ID, with a number at the end. The number is used to avoid duplicate files. If you send ID=2 three times the files will be named: ID2NR1, ID2NR2 and ID2NR3. The number chosen at the end is always the lowest available.

In addition to saving the files, the server shows some output when a file is received. This is used to debug or for statistics. The info showed contains: ID and NR of the fall, whether it was a fall(true) or not(false), the size of the sensor data arrays and the length of the recording.

The class "JsonParserFallData" in the server reads a file and prints out sensor values (or algorithm calculations) in a Microsoft Excel friendly way.

## 2.2 Wear

The watch application is simple in that it does not interact that much with the user, does not run any algorithm and does not communicate with anything but the phone.

### 2.2.1 Lifecycle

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

### 2.2.3 Defined Messages

The following messages are used to control the remote events on the phone or watch

- _START_MEASUREMENT:_ Triggers the watch to start collecting sensor events
- _STOP_MEASUREMENT_: Trigger the watch to stop collecting sensor events
- _MODE_PULL:_ Sets the watch to only send sensor events when asked for it
- _MODE_PUSH:_ Sets the watch to continuously send sensor events
- _START_PUSH:_ Used in conjuncture with MODE_PUSH and triggers the watch to send its sensor event buffer
- _START_ALARM:_ Starts the alarm view on the watch
- _STOP_ALARM:_ Stops the alarm on the phone and watch
- _ALARM_PROGRESS:_ Updates the progress of the countdown for the alarm. Used to synchronize the progress of the countdown with the one on the phone

### 2.2.4 Testing Modes

The app is designed to primarily store the sensor events in a buffer and only send them when the phone says it needs them. However, for testing purposes and shortage of time, the watch is now sending sensor event data continuously without interaction with the phone.

### 2.2.5 AlarmView

[See 2.1.2.2 AlarmView in mobile module](#2122-alarmview)

### 2.2.6 Sensor Handling

The wear app has two modes of operation, Push or Pull.

#### 2.2.6.1 Push Mode

In this mode the watch continuously sends it's sensor events to the phone. This mode was intended to only be used for development.

To set the watch to this mode set __ClientPaths.MODE_DEFAULT__ to __ClientPaths.MODE_PUSH__.

#### 2.2.6.2 Pull Mode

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

Our architecture allows for multiple devices to send their sensor data to our fall detection algorithm. You can attach your own devices to the system, and this section will show you how to do that. You are free to improve the algorithm and expand the SensorLocations and SensorDevices that are implemented.

#### 2.3.1.1 SensorSession

First, you need to create a SensorSession. A SensorSession object is composed of four components:
* Unique id : String
* Sensor type: int
* Sensor device: SensorDevice
* Sensor location: SensorLocation

and looks like this:

    new SensorSession(id, type, device, location);

You can in theory send in any sensor type from the android.hardware.Sensor class:

    Sensor.TYPE_ALL
    Sensor.TYPE_ACCELEROMETER
    Sensor.TYPE_AMBIENT_TEMPERATURE
    Sensor.TYPE_GAME_ROTATION_VECTOR
    Sensor.TYPE_GEOMAGNETIC_ROTATION_VECTOR
    Sensor.TYPE_GRAVITY
    Sensor.TYPE_GYROSCOPE
    Sensor.TYPE_GYROSCOPE_UNCALIBRATED
    Sensor.TYPE_HEART_RATE
    Sensor.TYPE_LIGHT
    Sensor.TYPE_LINEAR_ACCELERATION
    Sensor.TYPE_MAGNETIC_FIELD
    Sensor.TYPE_MAGNETIC_FIELD_UNCALIBRATED
    Sensor.TYPE_ORIENTATION
    Sensor.TYPE_PRESSURE
    Sensor.TYPE_PROXIMITY
    Sensor.TYPE_RELATIVE_HUMIDITY
    Sensor.TYPE_ROTATION_VECTOR
    Sensor.TYPE_SIGNIFICANT_MOTION
    Sensor.TYPE_STEP_COUNTER
    Sensor.TYPE_STEP_DETECTOR
    Sensor.TYPE_TEMPERATURE

but, for now only these sensors are accepted by our algorithm:

    Sensor.TYPE_GRAVITY
    Sensor.TYPE_ACCELEROMETER
    Sensor.TYPE_GYROSCOPE
    Sensor.TYPE_ROTATION_VECTOR

Sensor devices:

    SensorDevice.PHONE
    SensorDevice.WATCH

Sensor locations:

    SensorLocation.LEFT_ARM
    SensorLocation.RIGHT_ARM
    SensorLocation.LEFT_PANT_POCKET
    SensorLocation.RIGHT_PANT_POCKET
    SensorLocation.LEFT_PANT_BACK_POKET
    SensorLocation.RIGHT_PANT_BACK_POCKET
    SensorLocation.LEFT_JACKET_POCKET
    SensorLocation.RIGHT_JACKET_POCKET
    SensorLocation.HEAD          
    SensorLocation.NECK
    SensorLocation.STOMACH
    SensorLocation.PURSE
    SensorLocation.BACK
    SensorLocation.LEFT_FOOT
    SensorLocation.RIGHT_FOOT
    SensorLocation.LEFT_SHOULDER

for now only these sensor locations are accepted by our algorithm:

    SensorLocation.LEFT_ARM
    SensorLocation.RIGHT_ARM
    SensorLocation.LEFT_PANT_POCKET
    SensorLocation.RIGHT_PANT_POCKET

#### 2.3.1.2 SensorData

Once you have created a session, you are ready to create and send sensor data. A SensorData object is composed of three components:
* Sensor session: SensorSession
* Data: SensorDataObject
* Time captured: long (milliseconds since 1970)

and looks like this:

    new SensorData(session, data, time);

The sensor session is the same you created above, and is to be sent with all future sensor updates that correspond to the same info found in the session.

You create the data object with the sensor data you get from the onSensorChanged() (See android.hardware.SensorEventListener), event.values. You can either choose to use a clean wrapper class for the float[] value, SensorDataObject, or one of it's subclasses:

    AccelerometerData.class
    GravityData.class
    GyroscopeData.class
    LinearAccelerationData.class
    MagneticFieldData.class
    RotationVector.class
    SensorDataObject.class

These are very helpful to use, as they are more practical when used in the fall detection algorithm. The last parameter to a SensorData class is the time captured, this you will get from event.timestamp in the onSensorChanged() method. You send the data using EventBus, calling:

    EventBus.getDefault().post(sensordata);

Once you send this data, the algorithm will begin to use it to detect a fall. Make sure you have a good frequency sending data, but anything over 100Hz is not necessary.

#### 2.3.1.3 Limitations in Android

We have had some trouble receiving data at the requested rate from the android framework. This issue was most evident when the screen was turned off. Especially on the HTC One m8, sensor data frequency dropped to 3 readings per second when the screen was turned off. It's not something to work with in regards to fall detection. Please check the sensor frequency on the device you are developing on. You can simply do this by going to Controller.java class and change DBG_RATE to true. We were able to create a successful hack that restarts the sensor manager when the screen is turned off. [see 2.1.1.4 Broader Sensor Support for Devices](#2114-broader-sensor-support-for-devices)  This helped for some of the other devices, including Samsung Note 3. Samsung Galaxy S3 was the most stable device that we had access to at the time of this project. For the watch part, both devices are stable recording sensor data from the system, even if the screen is turned off.

### 2.3.2 Package System

The Controller class stores all sensor data objects incoming from all sensor sources connected to the system. In our current implementation, this would only include selected sensors from the phone and watch, but other devices could in theory be connected with some tweaking.

A HashMap stores all the SensorData objects with it's SensorSession id in a HashMap. Every second the Controller packs the collected data for the past two seconds and sends it to the Algorithm. The first second is then deleted to save space, while all the new data are put in a new HashMap. This means that the algorithm will receive a new SensorData pack every second consisting of the last two seconds. It will be overlap. 

### 2.3.3 Algorithm
**[see Chapter 3: Algorithm](https://github.com/iverasp/project_gravity/wiki/Chapter-3:-Algorithm)**

## 2.4 Resources

This module handles all resources needed for both the application and watch, such as images, strings, dimensions etc. Since all modules have access to this one, much of the library dependencies are in the resources module build.gradle file.