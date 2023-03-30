**[⯇Previous: Injectable Content Overview](https://github.com/Spatchy/Winside/wiki/Injectable-Content-Overview/) | [Next: Expose Addons Reference⯈](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference)**

***

# Winside API Overview
The Winside API is a collection of functions exposed to a Winsert on the `window.WinsideAPI` object. These functions allow for special functionality for Winserts to perform actions on a user's device outside of the Winsert's own sandbox. All the endpoints are asynchronous and hence return promises so they must be `await`ed or `.then` used to get the actual result.

> ⚠️ **Important:** From Winside version 2023.02 onwards, some API endpoints now require requesting permission from the user before they can be used. See the [`requestPermission`](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference/#requestpermission-) endpoint for details.

# Reference

### getAppVersion ![Introduced:2023.02](https://img.shields.io/badge/Introduced-2023.02-blue)
`window.WinsideAPI.getAppVersion()`

Will return the version of Winside being used

* **Required Permissions:** _none_
* **Params:** _none_
* **Returns:** <_string_> | The currently running version of Winside (i.e. `"2023.02"`)

***

### openLinkInBrowser ![Introduced:2023.01](https://img.shields.io/badge/Introduced-2023.01-blue)
`window.WinsideAPI.openLinkInBrowser(url)`

Will open the given url in the user's default browser. (The sidebar will not be closed)

* **Required Permissions:** _none_
* **Params:**
  * **url:** <_string_> | The URI the browser will navigate to.
* **Returns:** _none_

***

### requestPermission ![Introduced:2023.02](https://img.shields.io/badge/Introduced-2023.02-blue)
`window.WinsideAPI.requestPermission(winsertId, permission)`

From Winside version 2023.02 onwards, some API endpoints now require requesting permission from the user before they can be used. Calling this endpoint will prompt the user to either grant or deny the permission.

* **Required Permissions:** _none_
* **Params:**
  * **winsertId:** <_string_> | The Winsert's winsertId
  * **permission:** <_string_> | The name of the permission to request (Check the **Required Permissions** section of the endpoint you wish to use)
* **Returns:** <_boolean_> | True if the user granted the permission, false otherwise

***

### keepOpenInBackground ![Introduced:2023.02](https://img.shields.io/badge/Introduced-2023.02-blue)
`window.WinsideAPI.keepOpenInBackground(winsertId)`

Tell Winside to keep the rendered Winsert running in the background when the sidebar is closed

* **Required Permissions:**
  * `keepOpenInBackground`
* **Params:**
  * **winsertId:** <_string_> | The Winsert's winsertId
* **Returns:** <_undefined_> *OR* <_Error_> | returns nothing if the operation succeeds or an error if adequate permissions are not granted

***

### cancelKeepOpenInBackground ![Introduced:2023.02](https://img.shields.io/badge/Introduced-2023.02-blue)
`window.WinsideAPI.cancelKeepOpenInBackground(winsertId, killIfInBackground)`

Tell Winside to no longer keep the Winsert running in the background when the sidebar is closed. The Winsert can be killed immediately or when next opened and closed from the sidebar.

* **Required Permissions:**
  * `keepOpenInBackground`
* **Params:**
  * **winsertId:** <_string_> | The Winsert's winsertId
  * **killIfInBackground:** <_boolean (default: false)_> | True if the process should be killed immediately, otherwise it will be killed next time it is closed from the sidebar
* **Returns:** <_undefined_> *OR* <_Error_> | returns nothing if the operation succeeds or an error if adequate permissions are not granted

***

### sendNotification ![Introduced:2023.02](https://img.shields.io/badge/Introduced-2023.02-blue)
`window.WinsideAPI.sendNotification(winsertId, title, body)`

Send a desktop notification via Windows Action Center

> **Note:** As of 2023.3.0 HTML5 web notifications are now intercepted and treated as if they called this endpoint. This means they will only be shown if the `sendNotifications` permission is granted.

* **Required Permissions:**
  * `sendNotifications`
* **Params:**
  * **winsertId:** <_string_> | The Winsert's winsertId
  * **title:** <_string_> | The title to be displayed on the notification
  * **body:** <_string_> | The main text to be displayed on the notification
* **Returns:** <_undefined_> *OR* <_Error_> | returns nothing if the operation succeeds or an error if adequate permissions are not granted

***

### closeSidebar ![Removed:2023.02](https://img.shields.io/badge/Removed-2023.02-red)

***

**[⯇Previous: Injectable Content Overview](https://github.com/Spatchy/Winside/wiki/Injectable-Content-Overview/) | [Next: Expose Addons Reference⯈](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference)**

***

<details>
<summary><h6>Previous Versions of This Page</h6></summary>

[2023.01](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference/5be962f44fa94ae12e57adf83e4178c0d160a266)
</details>