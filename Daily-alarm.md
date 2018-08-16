[![Alarms](alarms.png)](alarms.png)

Three times are set to configure the app's timing:
* The **reminder time** at which the app checks the user's participation. If it fails it will retry after 5 minutes.
* The **latest reminder time** after which the app will stop trying to contact the server. If it has failed until then it will notify the user so he can try manually.
* When the **deadline** is reached the app removes the notification because the user cannot register anymore.

Normally, if the reminder frequency is set accordingly, the app checks the user's participation at the reminder time and eventually shows the "You haven't registered yet." notification:

If the app cannot contact the server it retries every 5 minutes until it succeeds or passes the latest reminder time. That could happen because the user is not connected to the internet. Then, the app stops trying to connect to the server and informs the user about it, also telling 

In the afternoon the app has to check whether the user has registered for the next day's meal.

That behavior is implemented using an alarm the system triggers every day at the same time. The app receives the alarm, checks whether the user has enabled notification for the next day and eventually proceeds to contact the server.

An alternative to a system alarm could be using Android's <code>JobScheduler</code> (https://developer.android.com/topic/performance/scheduling).

The alarm is set in <code>App.onCreate()</code> when the app is installed and in <code>BootReceiver.onReceive()</code> every time the device is booted (as all system alerts are cleared when the device is shut down). The exact time is set in the config file (<code>/res/values/raw/config.properties</code>). Of course the alarm should be triggered before it's too late for registration (at about 16:00). A reasonable time could be 13:00.

Besides the 'normal' reminder time a second timestamp denotes the latest reminder time at which the app should try to contact the server. If the app cannot reach the server on its first try it will retry to do so every 5 minutes until it succeeds or passes the latest reminder time. In case of the latter the user is notified that the server is not reachable and asked to check his participation himself. The latest reminder time should be early enough so that the user still has the chance to react (e.g. at 15:30). It must be after the normal reminder time.

If the app is installed or the device is booted during the 'reminder time window' it will behave as expected and eventually check for participation until the latest reminder time passes. If the app is installed or the device is booted after the latest reminder time the alarm will be set, triggered immediately and ignored.

It's worth noting that not every triggered alarm will lead to a server request. The app first checks the set reminder frequency and only requests the server if the user has enabled notification for the next day.

Technically, the code could have been written to only set alarms for the days before the ones the user wants to be notified for. The implementation, however, would be more complicated as multiple weekly alarms would need to be set depending on the user's setting for the reminder frequency instead of setting a single daily alarm.

Theoretically the alarm mechanism bears the risk that the alarm doesn't trigger timely. On Android, especially on the latest versions, alarms are inexact by design so that the system can batch alarms that are timed close to each other to reduce energy consumption. According to the docs an alarm could be triggered up to 150% too late (i.e. an alarm set to be triggered after one day might be triggered after 2.5 days). In practice, however, daily alarms are delayed at most by 10-15 minutes.