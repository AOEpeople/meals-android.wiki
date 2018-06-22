[![Navigation](navigation.png)](navigation.png)

## App closed

On the first startup the LOGIN screen is shown.

When opening the app after having left it the last screen is shown.

Note: Currently, the app does not automatically refresh the WebView when the app is resumed. Therefore, it is not detected when the user credentials have become invalid. This happens, for example, when the Active Directory password has been changed in the meantime. The user would have to refresh the screen manually to recognize that.

## LOGIN

Provided that the user entered valid credentials, clicking the **Login** button leads to the CURRENT WEEK screen.

Pressing the **Back** button closes the app.

## CURRENT WEEK

Clicking the **€** icon leads to the ACCOUNT screen.

Clicking the **Settings** entry in the menu leads to the SETTINGS screen.

**Swiping down** refreshes the screen. If the credetnials have become invalid the LOGIN screen is shown.

Pressing the **Back** button closes the app.

## ACCOUNT

Clicking the **€** icon on the ACCOUNT screen has no effect.

Clicking the **Settings** entry in the menu leads to the SETTINGS screen.

**Swiping down** refreshes the screen. If the credetnials have become invalid the LOGIN screen is shown.

Pressing the **Back** leads back to the CURRENT WEEK screen.

## SETTINGS

Pressing the **Back** button leads to the screen from where the user has opened the SETTINGS screen. If the credentials were changed and are now invalid the LOGIN screen is shown.

## Any Screen

The user stays on the same screen when rotating the device. Navigation (e.g. pressing the back button in the WebView) is not affected.

Pressing the **Home** or **Switch App** button pause the app as expected.
