# Project Gravity

## 1 Project description
The phone application is mainly developed for Samsung Galaxy S3 with Android 4.3. Though it has been tested on other devices, such as Samsung Galaxy S4, Samsung Note 3 and HTC One m8. While the watch application is mainly developed for the LG G Watch R. We've also tested it on the LG G Watch.

## 2 Setup

## 3 Architecture

The application is divided into 4 different modules: mobile, watch, controller, and resources. This diagram shows the dependencies:

![Module dependencies](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/module_dependencies.png)

As you can see in the diagram above, both the phone and the watch have access to the same classes, but for the watch, it's main advantage is mainly the Constants and POJO's classes. In that way, we get a standardised sensor data system for both the phone and watch

### 3.1 Mobile

This module includes all Android related code to build the phone application. It consists of three Activities, namely MainActivity, AdvancedActivity, and WizardMain and one android Service, MainService. (See AndroidManifest.xml)

#### 3.1.1 MainService

This service is always running and is automatically stared at boot, and is therefore the part of the application that everything important needs to pass through in one way or another. 

This service also handles notifications for the different states that the application can be in. The default notification is a persistent notification with a small icon and the simple text "Detecting". Once a fall i detected, the notification text changes to "Waiting to send alarm…" and a progress line is added to show the remaining time before an alarm is sent. The user can click on the notification in this state, which will start the application and allow the user to turn the alarm off. The notification text will also change if the alarm has been sent or cancelled, but will always return to it's default state after 5 seconds. The following image, represents the different alarm states that the application is in.

![State](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/state.png)

See **[Alarm](https://github.com/iverasp/project_gravity/wiki/Alarm)** for more information on how the Service starts the alarm when a fall is detected.

##### BootReceiver

#### 3.1.2 MainActivity

This is the main activity for the application, hence the name. It is the activity that is visible in the phones app drawer. It will show the AlarmFragment at all times, though the layout will vary if you are in "Advanced Mode".

##### 3.1.2.1 AlarmView

**[AlarmView](https://github.com/iverasp/project_gravity/wiki/AlarmView)**

#### 3.1.3 Wizard

The WizardMain activity will open when the user starts the application for the first time. This wizard will help the user understand the concept and how the application works. It uses a ViewPager to show different Fragments as pages. 
The fragment system used is customised for our wizard. We've created an abstract class called WizardTemplate which does some boilerplate code for us. Each of the wizard fragments needs to extend WizardTemplate and implement it's own init method.

    public abstract void init();

When you have extended WizardTemplate and added logic inside the init() function. You create the fragment using the method found in WizardTemplate called newInstance:

    protected static <T extends WizardTemplate> T newInstance(Class<T> clazz, int resId, int position);

As some of the pages are only designed in XML and does not need any additional logic, we've created a Fragment called WizardXMLOnly which only needs the resource of a XML layout. It's instantiated in this manner:

    Fragment fragment = WizardXMLOnly.newInstance(WizardXMLOnly.class, R.layout.YOUR_XML_FILE_NAME, position);

#### 3.1.4 Advanced

### 3.2 Wear

**[Watch](https://github.com/iverasp/project_gravity/wiki/Watch)**

#### 3.2.1 Connection

#### 3.2.2 AlarmView
[See 3.1.2.1 AlarmView in mobile module](#3121-alarmview)

#### 3.2.3 Sensor handling (Push/Pull/Buffer)

#### 3.2.4 Battery

### 3.3 Controller

This is a simplified sequence diagram for the Controller module. Each component will be explained further in this section.

![Controller System](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/sequence_sensor_data.png)

In short, the controller module does the following:

- Handle incoming sensor data
- Pack sensor data in reasonable sized packets, and sends them at a fixed rate to the algorithm
- Run the algorithm on each pack it receives
- Notify the MainService for any falls detected

For the longer version, read on.

#### 3.3.1 Sensor System
Sensor data is not delivered consistently from the Android framework on the HTC One m8 while the screen is turned off. We were able to create a successful hack that restarts the sensor manager when the screen is  turned off. This helped for some of the other devices, including Samsung Note 3. Samsung Galaxy S3 was the most stable device that we had access to at the time of this project. For the watch part, both devices are stable recording sensor data from the system, even if the screen is turned off.

**[Connect a sensor](https://github.com/iverasp/project_gravity/wiki/Connect-a-sensor)**

#### 3.3.2 Package system

#### 3.3.3 Algorithm

**[Algorithm](https://github.com/iverasp/project_gravity/wiki/Algorithm)**

### 3.4 Resources

## 4 Testing

## 5 Expansion possibilities

## 6 Libraries

## 7 Videos

## 8 Research Paper

## 9 License