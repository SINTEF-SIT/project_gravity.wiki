## Content:

###[3.1 Mobile](#31-mobile)

* **[3.1.1 MainService](#311-mainservice)**
* **[3.1.1.1 Notification](#3111-notification)**
* **[3.1.1.2 Notification/Alarm States](#3112-notification/alarmstates)**
* **[3.1.1.3 Fall Detection Response](#3113-fall-detection-response)**
* **[3.1.1.4 Broader Sensor Support](#3114-broader-sensor-support)**
* **[3.1.1.5 BootReceiver](#3115-bootreceiver)**
* **[3.1.2 MainActivity](#312-mainactivity)**

###[3.2 Wear](#32-wear)

* **[3.2.1 Lifecycle](#321-lifecycle)**
* **[3.2.2 Connection](#322-connection)**
* **[3.2.3 Defined Messages](#323-defined-messages)**
* **[3.2.4 Testing Modes](#324-testing-modes)**
* **[3.2.5 AlarmView](#325-alarmview)**
* **[3.2.6 Sensor Handling](#326-sensor-handling)**
* **[3.2.6.1 Push Mode](#3261-push-mode)**
* **[3.2.6.2 Pull Mode](#3262-pull-mode)**
* **[3.2.6.3 Buffer](#3263-buffer)**
* **[3.2.7 Battery](#327-battery)**

### [3.3 Controller](#23-controller)

* **[3.3.1 Sensor System](#331-sensor-system)**
* **[3.3.1.3 Limitations in Android](#3313-limitations-in-android)**
* **[3.3.2 Package System](#332-package-system)**
* **[3.3.3 Algorithm](#333-algorithm)**

### [3.4 Resources](#24-resources)

-
## Class Diagram

[[https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/class_diagram.png]](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/class_diagram.png)

The application is divided into 4 different modules: mobile, watch, controller, and resources. This diagram shows the dependencies:

![Module dependencies](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/module_dependencies.png)

As you can see in the diagram above, both the phone and the watch have access to the same classes, but for the watch, it's main advantage is mainly the Constants and POJO's classes. In that way, we get a standardised sensor data system for both the phone and watch

## 3.1 Mobile

This module includes all Android related code to build the phone application. It consists of three Activities, namely MainActivity, AdvancedActivity, and WizardMain, and two android Services, MainService and WearDataReceiver. (See AndroidManifest.xml for more details). All components pertaining to the phone application will be discussed in this chapter. We'll start with the MainService class.

### 3.1.1 MainService

This service is automatically started at boot and is always running, therefore it is the part of the application that connects everything together. The service listens for falls detected, handles the core logic of alarm states and notifications. 

#### 3.1.1.1 Notification
The default notification is a persistent notification with a small icon and the simple text "Detecting". Once a fall i detected, the notification text changes to "Waiting to send alarm…" and a progress line is added to show the remaining time before an alarm is sent. The user can click on the notification in this state, which will start the application and allow the user to turn the alarm off. The notification text will also change if the alarm has been sent or cancelled, but will always return to it's default state after 5 seconds. 

#### 3.1.1.2 Notification/Alarm States
The following image, represents the different alarm states that the application is in. Each time a cycle has ended (in the END state), it will start a new cycle after 5 seconds at the START state.

![State](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/state.png)


In the MainService class you can find the following enum that represents the different states:

    public enum TimerState {
        PENDING, TIMER_RUNNING, TIMER_CANCELLED, ALARM_SENT,
    }

#### 3.1.1.3 Fall Detection Response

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

#### 3.1.1.4 Broader Sensor Support

Although sensor frequency is stable on Samsung Galaxy S3, there are many devices that are unstable. For this reason, the service also creates a [WakeLock](http://developer.android.com/reference/android/os/PowerManager.WakeLock.html) that will force the device to stay on at the level that was requested when the wake lock was created. The service then listens for Intent.ACTION_SCREEN_OFF (events created by the Android system each time the screen has turned off), and restarts the phones sensor manager. This has been proven helpful on a few devices, including the Samsung Galaxy Note 3. See ["Getting Android Sensor Events While The Screen is Off"](http://nosemaj.org/android-persistent-sensors) for more information. To our knowledge, this addition has no negative impact on devices where sensor frequency is already stable. 

#### 3.1.1.5 BootReceiver

This is not part of the service, but it starts the service when it receives an Intent with action: "android.intent.action.BOOT_COMPLETED". (See AndroidManifest.xml in the mobile module)

### 3.1.2 MainActivity

This is the main activity for the application, hence the name. It is the activity that is visible in the phones application drawer. It will only show the AlarmFragments content, though the layout will vary if you are in "Advanced Mode".

For more information see [2.1 MainActivity](https://github.com/iverasp/project_gravity/wiki/Chapter-2:-User-Guide#21-mainactivity)

## 3.2 Wear

The watch application is simple in that it does not interact that much with the user, does not run any algorithm and does not communicate with anything but the phone.

### 3.2.1 Lifecycle

The app installs itself as a service and runs in the background where it does the following procedures:

- Collect sensor events and store in circular buffer
- Sends the buffer to the phone when the phone asks for it
- Starts a view showing a button and a countdown when an alarm is triggered, mirroring the active interface on the phone
    - If the users presses the button the alarm shuts off
    - The countdown is synchronized with the phone
    - If the user presses the button on the phone the view is discarded

### 3.2.2 Connection

The connection between the phone and the watch utilizes the Bluetooth Low Energy (BLE) stack and the appropriate Android API functions.

The communication consists of both Messages and Data Items. __DataItem__ is used to encapsulate sensor events when sending them from the watch to the phone. For other communication needs (starting and stopping the alarm, changing modes etc) simple [messages](https://developer.android.com/reference/com/google/android/gms/wearable/MessageApi.html) are used.

- Messages are used for starting and stopping events such as the alarm and triggering the watch to send its buffer to the phone.
- Data Items are used to encapsulate and send the buffer

### 3.2.3 Defined Messages

The following messages are used to control the remote events on the phone or watch

- _START_MEASUREMENT:_ Triggers the watch to start collecting sensor events
- _STOP_MEASUREMENT_: Trigger the watch to stop collecting sensor events
- _MODE_PULL:_ Sets the watch to only send sensor events when asked for it
- _MODE_PUSH:_ Sets the watch to continuously send sensor events
- _START_PUSH:_ Used in conjuncture with MODE_PUSH and triggers the watch to send its sensor event buffer
- _START_ALARM:_ Starts the alarm view on the watch
- _STOP_ALARM:_ Stops the alarm on the phone and watch
- _ALARM_PROGRESS:_ Updates the progress of the countdown for the alarm. Used to synchronize the progress of the countdown with the one on the phone

### 3.2.4 Testing Modes

The app is designed to primarily store the sensor events in a buffer and only send them when the phone says it needs them. However, for testing purposes and shortage of time, the watch is now sending sensor event data continuously without interaction with the phone.

### 3.2.6 Sensor Handling

The wear app has two modes of operation, Push or Pull.

#### 3.2.6.1 Push Mode

In this mode the watch continuously sends it's sensor events to the phone. This mode was intended to only be used for development.

To set the watch to this mode set __ClientPaths.MODE_DEFAULT__ to __ClientPaths.MODE_PUSH__.

#### 3.2.6.2 Pull Mode

In this mode the watch will store it's sensor events in a FIFO buffer. When the phone sends a command to retrieve the buffer, the watch will send it to the phone.

This mode was intended to be used to decrease battery consumption on the watch and phone by only utilizing the Bluetooth stack when necessary. It will only work with algorithms that bases a fall by prioritizing the sensor events on the phone and accompany those with the sensor events on the watch when a fall is suspected.

To set the watch to this mode set __ClientPaths.MODE_DEFAULT__ to __ClientPaths.MODE_PULL__.

The watch will send its buffer each time it receives a message defined by __ClientPaths.START_PUSH__. This can be triggered by getting an instance of the __RemoteSensorManager__ and triggering its __getBuffer()__ method.

    RemoteSensorManager.getInstance().getBuffer();

#### 3.2.6.3 Buffer

The buffer used with pull mode is an [Apache Commons CircularFifoBuffer](https://commons.apache.org/proper/commons-collections/javadocs/api-3.2.1/org/apache/commons/collections/buffer/CircularFifoBuffer.html). The buffer is of set size and should be tuned to work with the needs of the algorithm. As of now it is set to contain approximately three seconds worth of sensor events.

### 3.2.7 Battery

As discussed above the battery consumption should decrease if the app is used with the pull mode instead of the push mode.

## 3.3 Controller

This is a simplified sequence diagram for the Controller module. Each component will be explained further in this section.

![Controller System](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/sequence_sensor_data.png)

In short, the controller module does the following:

- Handle incoming sensor data
- Pack sensor data in reasonable sized packets, and sends them at a fixed rate to the algorithm
- Run the algorithm on each pack it receives
- Notify the MainService for any falls detected

For the longer version, read on.

### 3.3.1 Sensor System

Our architecture allows for multiple devices to send their sensor data to our fall detection algorithm. You can attach your own devices to the system, and this section will show you how to do that. You are free to improve the algorithms and expand the SensorLocations and SensorDevices that are implemented.

The following is a short description on the main components in regards to the sensor system. A more thorough guide is found in [2.4 How to Handle Sensor Data](https://github.com/iverasp/project_gravity/wiki/Chapter-2:-User-Guide#24-how-to-handle-sensor-data)

A SensorSession object is composed of four components:

Unique id : String
Sensor type: int
Sensor device: SensorDevice
Sensor location: SensorLocation
and looks like this:

     new SensorSession(id, type, device, location);

A SensorData object is composed of three components:

Sensor session: SensorSession
Data: SensorDataObject
Time captured: long (milliseconds since 1970)
and looks like this:

    new SensorData(session, data, time);

You create the sensor data object with the sensor data you get from the onSensorChanged() (See android.hardware.SensorEventListener), event.values. You can either choose to use a simple wrapper class for the float[] value, SensorDataObject, or one of it's subclasses:

    AccelerometerData.class
    GravityData.class
    GyroscopeData.class
    LinearAccelerationData.class
    MagneticFieldData.class
    RotationVector.class
    SensorDataObject.class


You send the data using EventBus, calling:

    EventBus.getDefault().post(SensorData.class);

Once you send this data, the algorithm will begin to use it to detect a fall. Make sure you have a good frequency sending data, but anything over 100Hz is not necessary.

#### 3.3.1.3 Limitations in Android

We have had some trouble receiving data at the requested rate from the android framework. This issue was most evident when the screen was turned off. Especially on the HTC One m8, sensor data frequency dropped to 3 readings per second when the screen was turned off. It's not something to work with in regards to fall detection. Please check the sensor frequency on the device you are developing on. You can simply do this by going to Controller.java class and change DBG_RATE to true. We were able to create a successful hack that restarts the sensor manager when the screen is turned off. [see 2.1.1.4 Broader Sensor Support](#2114-broader-sensor-support)  This helped for some of the other devices, including Samsung Note 3. Samsung Galaxy S3 was the most stable device that we had access to at the time of this project. For the watch part, both devices are stable recording sensor data from the system, even if the screen is turned off.

### 3.3.2 Package System

The Controller class stores all sensor data objects incoming from all sensor sources connected to the system. In our current implementation, this would only include selected sensors from the phone and watch, but other devices could in theory be connected with some tweaking.

A HashMap stores all the SensorData objects with it's SensorSession id in a HashMap. Every second the Controller packs the collected data for the past two seconds and sends it to the Algorithm. The first second is then deleted to save space, while all the new data are put in a new HashMap. This means that the algorithm will receive a new SensorData pack every second consisting of the last two seconds. It will be overlap. 

### 3.3.3 Algorithm
**[see Chapter 4: Algorithm](https://github.com/iverasp/project_gravity/wiki/Chapter-4:-Algorithm)**

## 3.4 Resources

This module handles all resources needed for both the application and watch, such as images, strings, dimensions etc. Since all modules have access to this one, much of the library dependencies are in the resources module build.gradle file.