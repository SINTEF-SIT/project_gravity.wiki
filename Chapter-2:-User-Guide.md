## Content:

###[2.1 MainActivity](#21-mainactivity)

* **[2.1.1 AlarmFragment](#211-alarmfragment)**
* **[2.1.2 AlarmView](#212-alarmview)**
* **[2.1.3 Enable Advanced Mode](#213-enable-advanced-mode)**

###[2.2 Wizard](#22-wizard)

###[2.3 Advanced Mode](#23-advanced-mode)

* **[2.3.1 Graph](#231-graph)**
* **[2.3.2 Thresholds and Algorithms](#232-thresholds-and-algorithms)**
* **[2.3.3 Recording and Record History](#233-recording-and-record-history)**
* **[2.3.3.1 Sensor Receiving Server](#2331-sensor-receiving-server)**

###[2.4 Sensor System](#24-sensor-system)

* **[2.4.1 SensorSession](#241-sensorsession)**
* **[2.4.2 SensorData](#242-sensordata)**

-

This Chapter will give an overview of how to use the different components in the application. You might want to read up on the Architecture of the application if you find things confusing. See [Chapter 3: Architecture](https://github.com/iverasp/project_gravity/wiki/Chapter-3:-Architecture)

## 2.1 MainActivity

### 2.1.1 AlarmFragment

The AlarmFragment is the only content that should be visible to the end user in our current implementation. The idea is that the user never actually uses the application, other than in case of a fall. The View is an AlarmView, and is made to show the two states that the user sees, either no alarm, or an alarm is about to go off:

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_no_alarm.png | height = 400px ]]
[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_alarm_progress.png | height = 400px ]]

For future development, we think that  some sort of history or an activity log would greatly benefit the user. The user would then be able to see when alarms has gone off, an if the next of kin or caretaker has been notified or are on their way to help. 

### 2.1.2 AlarmView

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

### 2.1.3 Enable Advanced Mode

You can enable Advanced Mode by clicking on the background **7 times in a row**. (This is the same way as other unlocking methods used by Google.) You enter the Advanced menu or disable Advanced Mode by clicking on the on the overflow menu in the top right corner, and choosing the desired action.

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_enabling_advanced_mode.png | height = 400px ]]
[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_menu_with_advanced_mode.png | height = 400px ]]

[See 2.3 Advanced Mode for more details](#23-advanced-mode)

## 2.2 Wizard

The WizardMain activity will open when the user starts the application for the first time. This wizard will help the user understand the concept and how the application works. It uses a ViewPager to show different Fragments as pages. 
The fragment system used is customised for our wizard. We've created an abstract class called WizardTemplate which does some boilerplate code for us. Each of the wizard fragments needs to extend WizardTemplate and implement it's own init method.

    public abstract void init();

When you have extended WizardTemplate and added logic inside the init() function. You create the fragment using the method found in WizardTemplate called newInstance:

    protected static <T extends WizardTemplate> T newInstance(Class<T> clazz, int resId, int position);

As some of the pages are only designed in XML and does not need any additional logic, we've created a Fragment called WizardXMLOnly which only needs the resource of a XML layout. It's instantiated in this manner:

    Fragment fragment = WizardXMLOnly.newInstance(WizardXMLOnly.class, R.layout.YOUR_XML_FILE_NAME, position);

## 2.3 Advanced Mode

In Advanced Mode you're able to debug many things like, the retrieval of sensor data, change algorithms, change thresholds, record sensor data, turn alarm on or off, and force start the alarm. This mode has been very useful in both testing and developing the application. 

### 2.3.1 Graph

All connected sensors will be shown in the graph with their SensorSession id. More on the sensor system in 3.3.1. You can zoom in, zoom out and reset zoom.

### 2.3.2 Thresholds and Algorithms

In this view you can change the algorithm used for fall detection. You can change thresholds for the different parts of the algorithm as well.

For future development, there should be a better system to include these algorithms and thresholds in this menu. Only the relevant thresholds should be shown to the selected algorithm.

### 2.3.3 Recording and Record History

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_record.png | height = 400px ]]

The software supports recording of sensor data. This is found in the "record" tab under "advanced". 
The purpose of this is to analyze data from falls to optimize (or debug) the algorithms and/or thresholds.
The RecordFragment class records sensor data and evaluations from the algorithms. These objects are put in a json-file, and sent to a server.

When you press record, the alarm function is turned off and the RecordFragment class starts listening on the bus. When you are done recording you need to manually activate the alarm-function again. This is done with a slider in the upper right corner of the advanced tab.

The RecordFragment class listens on the eventBus on two data types: RecordEventData and RecordAlgorithmData

RecordEventData is output from the currently running algorithm. It consist of calculations done within each algorithm. Each RecordEventData object consists of: 
1. SensorDataType. 
2. Value 
3. The current system time. 
Examples of types are: "Total acceleration" and "Vertical acceleration". The data is put on to the eventBus immediately after the calculations are done

RecordAlgorithmData is whether an algorithm returned "true" or "false" on a specific set of sensor data. The RecordAlgorithmData contains: 1. ID - which is the system time when the algorithm began to evaluate the specific sensor data. 2: Name - which algorithm did the evaluation. 3: isFall - whether this data in this algorithm was considered a fall. 4: - The time of the evaluation.

Since the algorithms are connected in a chain, the "ID" field of the RecordAlgorithmData is used to follow a specific set of sensor data throughout the algorithms. If all the algorithms return "true" - it is considered a fall. If one algorithms returns "false" the set of sensor data is discarded - and no more algorithms will evaluate them.

The RecordFragment class sorts the RecordAlgorithmData on the "ID" field, this makes the process of following a set of algorithm calls easier.

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_recording.png | height = 400px ]]
[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_send_recording.png | height = 400px ]]

When you press the stop button in the record view, you are asked to fill out the fall case ID and the URL and port of the server you want to send to. When you click send a TCP connection is established, the json-file gets sent, and the connection is closed.
The last 10 recordings are stored locally and are able to be re-sent if needed. This is done in the "Record History" tab.

[[ https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/app_screen_record_history.png | height = 400px ]]

#### 2.3.3.1 Sensor Receiving Server

A java server is developed to receive the sensor data. The server is kept in this repository: https://github.com/OleHalvor/GravityServer
The main purpose of the server is to store the sensor recordings to files. The server also contains a class for parsing the data.

The server listenes on a given port, and everything that comes in is saved to a .json file. The server also tries to retrieve the fall case ID from the json-file. The file is named after the fall ID, with a number at the end. The number is used to avoid duplicate files. If you send ID=2 three times the files will be named: ID2NR1, ID2NR2 and ID2NR3. The number chosen at the end is always the lowest available.

In addition to saving the files, the server shows some output when a file is received. This is used to debug or for statistics. The info showed contains: ID and NR of the fall, whether it was a fall(true) or not(false), the size of the sensor data arrays and the length of the recording.

The class "JsonParserFallData" in the server reads a file and prints out sensor values (or algorithm calculations) sequentially after type. The beginning of a new type is marked with "------------TYPE----------". “.” Are changed to “,” for better Excel interpretation. If there is watch data available, it gets printed after the phone values.
Since the files contains timestamps of both algorithm evaluations and of sensor data readings, it’s possible to check exactly what sensor reading caused a fall to be detected. However, we did this manually by looking directly on the graphs maxima.


## 2.4 How to Handle Sensor Data

### 2.4.1 SensorSession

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

### 2.4.2 SensorData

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