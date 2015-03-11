The watch application is simple in that it does not interact that much with the user, does not run any algorithm and does not communicate with anything but the phone.

### The lifecycle of the app

The app installs itself as a service and runs in the background where it does the following procedures:

- Collect sensor events and store in circular buffer
- Sends the buffer to the phone when the phone asks for it
- Starts a view showing a button and a countdown when an alarm is triggered, mirroring the active interface on the phone
    - If the users presses the button the alarm shuts off
    - The countdown is synchronized with the phone
    - If the user presses the button on the phone the view is discarded

#### Sensor event buffer

The app continuously records sensor events in a circular FIFO buffer (Apache Commons CircularFifoBuffer). The buffer is of a set size that accommodates the needs of the algorithm on the phone.

#### Bluetooth communication

The communication consists of both Messages and Data Items.

- Messages are used for starting and stopping events such as the alarm and triggering the watch to send its buffer to the phone.
- Data Items are used to encapsulate and send the buffer

##### Defined messages

The following messages are used to control the remote events on the phone or watch

__START_MEASUREMENT:__ Triggers the watch to start collecting sensor events

    STOP_MEASUREMENT: Trigger the watch to stop collecting sensor events
    MODE_PULL: Sets the watch to only send sensor events when asked for it
    MODE_PUSH: Sets the watch to continuously send sensor events
    START_PUSH: Used in conjuncture with MODE_PUSH and triggers the watch to send its sensor event buffer
    START_ALARM: Starts the alarm view on the watch
    STOP_ALARM: Stops the alarm on the phone and watch
    ALARM_PROGRESS: Updates the progress of the countdown for the alarm. Used to synchronize the progress of the countdown with the one on the phone

#### Testing modes

The app is designed to primarily store the sensor events in a buffer and only send them when the phone says it needs them. However, for testing purposes, the app is also able to continuously send the sensor events without interaction with the phone.