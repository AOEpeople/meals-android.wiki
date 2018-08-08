The web app as well as the Android wrapper both support English and German, currently. 

While the Android wrapper's language is managed by the system (i.e. changing the system's language will automatically change the Android wrapper's language) the web app's language can be changed in the SettingsActivity. The set value is stored in the SharedPreferences. 

When the app is started for the first time it will be set to the system's language. Later it can be changed by the user and will not be affected by changes to the system's language.

Should it be necessary to change any language related code it might be important to know that the WebView will set it's "Accept-Language" header according to the system's language. It appears that there is no way to read or set that header.