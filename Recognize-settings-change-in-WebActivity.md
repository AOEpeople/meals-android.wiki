Originally, the WebActivity implemented OnSharedPreferencesChangeListener to be notified immediately when settings changed. However, that caused several problems. For example:
* Setting wrong credentials caused the WebActivity in the background to reload and start the LoginActivity while the SettingsActivity was shown
* Nothing happened if the WebActivity was killed in the background (e.g. because memory was low)

Therefore, the WebActivity checks for settings changes actively in onResume() now. The following conditions are checked in the given order:
1) Have the credentials changed? If so, re-login.
2) Has the language changed? If so, switch it.
3) Is the shown page valid? If not, re-login.

The main page (showing the menu) and the balance page are valid. All others (especially the login page) are invalid.

That mechanism does not cover the case that the user changes both his credentials and the language at the same time. onResume() would recognize the credentials change but ignore the language change. Therefore, onPageFinished() also checks that the loaded page's language matches the set language and reloads if that is not the case. 

That means that two page loads are necessary to accomodate both changes. Unfortunately, covering both changes with a single page load is not possible as two different URLs need to be requested. The web app simply doesn't allow changing credentials and language simultaneously.
