# Application

## Project description
The phone application is mainly developed for Samsung Galaxy S3 with Android 4.3. Though it has been tested on other devices, such as Samsung Galaxy S4, Samsung Note 3 and HTC One m8. While the watch application is mainly developed for the LG G Watch R. We've also tested it on the LG G Watch.

## Setup

## Architecture

The application is divided into 4 different modules: mobile, watch, controller, and resources. This diagram shows the dependencies:

![Module dependencies](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/module_dependencies.png)

As you can see in the diagram above, both the phone and the watch have access to the same classes, but for the watch, it's main advantage is mainly the Constants and POJO's classes. In that way, we get a standardised sensor data system.

### Mobile

This module includes all Android related code to build the phone application. It consists of three Activities, namely MainActivity, AdvancedActivity, and WizardMain and one android Service, MainService. (See AndroidManifest.xml)

#### MainService

This service is always running (and is automatically stared by the phone when restarted - Not implemented yet). It creates a persistent notification with a small icon and the simple text "Detecting".

See **[Alarm](https://github.com/iverasp/project_gravity/wiki/Alarm)** for more information on how the Service starts the alarm when a fall is detected.

#### MainActivity

This is the main activity for the application, hence the name. It is the activity that is visible in the phones app drawer. It will show the AlarmFragment at all times, though the layout will vary if you are in "Advanced Mode".

<h5 id="AlarmView">AlarmView</h5>

**[AlarmView](https://github.com/iverasp/project_gravity/wiki/AlarmView)**

#### Wizard

The WizardMain activity will open when the user starts the application for the first time. This wizard will help the user understand the concept and how the application works. It uses a ViewPager to show different Fragments as pages. 
The fragment system used is customised for our wizard. We've created an abstract class called WizardTemplate which does some boilerplate code for us. Each of the wizard fragments needs to extend WizardTemplate and implement it's own init method.

    public abstract void init();

When you have extended WizardTemplate and added logic inside the init() function. You create the fragment using the method found in WizardTemplate called newInstance:

    protected static <T extends WizardTemplate> T newInstance(Class<T> clazz, int resId, int position);

As some of the pages are only designed in XML and does not need any additional logic, we've created a Fragment called WizardXMLOnly which only needs the resource of a XML layout. It's instantiated in this manner:

    Fragment fragment = WizardXMLOnly.newInstance(WizardXMLOnly.class, R.layout.YOUR_XML_FILE_NAME, position);

#### Advanced

### Wear

**[Watch](https://github.com/iverasp/project_gravity/wiki/Watch)**

#### Connection

#### AlarmView

**[See AlarmView in mobile module](https://github.com/iverasp/project_gravity/wiki/Home#AlarmView)**

#### Sensor handling (Push/Pull/Buffer)

#### Battery

### Controller

#### Sensor System
Sensor data is not delivered consistently from the Android framework on the HTC One m8 while the screen is turned off. We were able to create a successful hack that restarts the sensor manager when the screen is  turned off. This helped for some of the other devices, including Samsung Note 3. Samsung Galaxy S3 was the most stable device that we had access to at the time of this project. For the watch part, both devices are stable recording sensor data from the system, even if the screen is turned off.

**[Connect a sensor](https://github.com/iverasp/project_gravity/wiki/Connect-a-sensor)**

#### Package system

#### Algorithm

**[Algorithm](https://github.com/iverasp/project_gravity/wiki/Algorithm)**

### Resources

## Testing

## Expansion possibilities

## Libraries

## Videos

## Research Paper

## License