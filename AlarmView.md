We've created a simple custom View that incorporates an Alarm Timer and click events handler.
If you wish to add this view to your Activity, all you have to do is create a new AlarmView instance using:

    AlarmView alarmView = new AlarmView(Activity activity, int layout_id);

You need to pass the activity because we run some operations in the ui thread. 
The layout id need to reference a xml layout resource. The root layout needs to be a FrameLayout, and include three important views:

    TextView with id <item type="id" name="alarm_text"/>
    sintef.android.controller.utils.DonutProgress with id <item type="id" name="alarm_progress"/>
    View with id <item type="id" name="alarm_progress_background"/>

Once you have created the AlarmView, you can add it to the Activity using

    setContentView(alarmView);

StopListener
startAlarm();
stopAlarm();
setAlarmProgress(int progress);
