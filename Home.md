# Welcome to the Project Gravity!

We're studying computer science @NTNU, and are doing a project for SINTEF as our final bachelor project.
The main goal of the project is to make a fall detection system using an Android phone and watch. We'll try to make the detection more reliable by using the accelerometer and other sensors from both devices. Other goals include the use of multiple algorithms and refine the detection system.

# Application

The application is developed for Android 4.4+. It is divided into 4 different modules: mobile, watch, controller, and resources. This diagram shows the dependencies:

![Module dependencies](https://raw.githubusercontent.com/iverasp/project_gravity/master/wiki_resources/module_dependencies.png)

## Mobile module:

This module includes all Android related code to build the phone application. It consists of three Activities, namely MainActivity, AdvancedActivity, wizard/WizardMain and one Service, MainService. (See AndroidManifest.xml)

### WizardMain

The WizardMain activity will open when the user starts the application for the first time. This wizard will help the user understand the concept and how the application works. It uses a ViewPager to show different Fragments as pages. 
The fragment system used is customised for our wizard. We've created an abstract class called WizardTemplate which does some boilerplate code for us. Each of the wizard fragments needs to extend WizardTemplate and implement it's own init method.

    public abstract void init();

When you have extended WizardTemplate and added logic inside the init() function. You create the fragment using the method found in WizardTemplate called newInstance:

    protected static <T extends WizardTemplate> T newInstance(Class<T> clazz, int resId, int position);

As some of the pages are only designed in XML and does not need any additional logic, we've created a Fragment called WizardXMLOnly which only needs the resource of a XML layout. It's instantiated in this manner:

    Fragment fragment = WizardXMLOnly.newInstance(WizardXMLOnly.class, R.layout.YOUR_XML_FILE_NAME, position);

### MainService

This service is always running (and is automatically stared by the phone when restarted - Not implemented yet). It creates a persistent notification with a small icon and the simple text "Detecting".

See **[Alarm](https://github.com/iverasp/project_gravity/wiki/Alarm)** for more information on how the Service starts the alarm when a fall is detected.



## All uContent
**[Connect a sensor](https://github.com/iverasp/project_gravity/wiki/Connect-a-sensor)**

**[Algorithm](https://github.com/iverasp/project_gravity/wiki/Algorithm)**

**[Watch](https://github.com/iverasp/project_gravity/wiki/Watch)**

**[AlarmView](https://github.com/iverasp/project_gravity/wiki/AlarmView)**

