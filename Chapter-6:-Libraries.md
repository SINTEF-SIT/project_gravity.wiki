#### EventBus

[github.com/greenrobot/EventBus](https://github.com/greenrobot/EventBus).

It's an open source library that allows the application to have a single event channel for the whole system. Any publisher can publish data onto the bus, and then in turn, any subscriber can grab the data it needs from the bus as it is sent through the event bus. This EventBus system removes much of the complexity and ensures that classes stay loosely coupled. Having a loosely coupled architecture helps future developers implementing classes and interfaces of their own liking and structure.

#### CircularFifoBuffer

[Apache Commons CircularFifoBuffer](https://commons.apache.org/proper/commons-collections/javadocs/api-3.2.1/org/apache/commons/collections/buffer/CircularFifoBuffer.html)

Utilized by the wear app to keep recorded sensor events locally (typically 3 seconds worth of sensor events).

#### AChartEngine

[achartengine.org/](http://www.achartengine.org/)

Used for generating graphs of sensor events in the app on the phone.

#### Google Play Services

[Google Play Service](http://developer.android.com/google/play-services/setup.html)

Used for Bluetooth communication between the phone and watch.