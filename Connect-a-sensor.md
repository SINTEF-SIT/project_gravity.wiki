Our architecture allows for multiple devices to send their sensor data to our fall detection algorithm. You can attach your own devices to the system, and this section will show you how to do that. You are free to improve the algorithm and expand the SensorLocations and SensorDevices that are implemented.

## SensorSession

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

## SensorData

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

