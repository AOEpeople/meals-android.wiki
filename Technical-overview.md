[![Overview](overview.png)](overview.png)

The app consists of three activities:
* <code>WebActivity</code> shows the actual web app in a <code>WebView</code>. It takes the user's credentials from the SharedPreferences to display the menu or balance page and assures that the page's language matches the set one. If another page is rendered (e.g. the login page after setting wrong credentials) <code>LoginActivity</code> is started. Furthermore, the user can open the <code>SettingsActivity</code> via the app bar.
* <code>LoginActivity</code> prompts the user for his credentials. When clicking **Login** the credentials are stored in the <code>SharedPreferences</code> and the app navigates back to <code>WebActivity</code> which will try to login with the new credentials.
* <code>SettingsActivity</code> contains <code>SettingsFragment</code> which generates the UI from <code>preferences.xml</code>. It allows setting the credentials (username and password), the web app's language and the reminder frequency. It stores its values in the <code>SharedPreferences</code>

The <code>SharedPreferences</code> stores the user's settings mentioned above and a flag that is used to recognize the app's first start.

Finally, the following two <code>BroadcastReceiver</code>s are used to realize server communication:
* <code>AlarmReceiver</code> is triggered once a day and checks whether the user wants to be notified in case he missed to enroll for lunch. If so, it requests the server for the users enrollment and notifies the user if he has forgotten to register.
* As all system alarms are canceled when the device shuts down <code>BootReceiver</code> is responsible for settings the alarm again as soon as the device boots.
