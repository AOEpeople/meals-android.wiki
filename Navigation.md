[![Navigation](navigation.png)](navigation.png)

## App closed

On the first startup the LOGIN screen is shown.

When opening the app after having left it the last screen is shown.

Note: Currently, the app does not automatically refresh the WebView when the app is resumed. Therefore, it is not detected when the user credentials have become invalid. This happens, for example, when the Active Directory password has been changed in the meantime. The user would have to refresh the screen manually to recognize that.

## Any Screen

| Action | Expected Result | Note |
| --- | --- | --- |
| Rotate device. | User stays on same screen. | No entries must be added to the browser history. |

## LOGIN

| Action | Expected Result | Note |
| --- | --- | --- |
| Enter valid credentials. Press **Login** button. | CURRENT WEEK screen is shown. | |
| Enter invalid credentials. Press **Login** button. | LOGIN screen is shown with (new) invalid credentials. | No credentials are invalid credentials. |
| Press **Back** button. | App closes. | |

## CURRENT WEEK

| Action | Expected Result | Note |
| --- | --- | --- |
| Press **€** icon. | ACCOUNT screen is shown. | |
| Press **Settings** icon in menu. | SETTINGS screen is shown. | |
| Swipe down. | Web page refreshes. If settings were changed outside of app: LOGIN screen is shown. | Expired session token should lead to automatic login. |
| Press **Back** button. | App closes. | |

## ACCOUNT

| Action | Expected Result | Note |
| --- | --- | --- |
| Press **€** icon. | No effect. | No entry must be added to browser history. |
| Press **Settings** icon in menu. | SETTINGS screen is shown. | |
| Swipe down. | Web page refreshes. If settings were changed outside of app: LOGIN screen is shown. | Expired session token should lead to automatic login. That leads to the CURRENT WEEK screen. Therefore, the current implementation does not perfectly comply with the specification. |
| Press **Back** button. | CURRENT WEEK screen is shown. | |

## SETTINGS

| Action | Expected Result | Note |
| --- | --- | --- |
| Press **Back** button. | Screen from where the user opened the settings is shown. |
