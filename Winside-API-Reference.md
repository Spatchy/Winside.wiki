**[⯇Previous: Injectable Content Overview](https://github.com/Spatchy/Winside/wiki/Injectable-Content-Overview/) | [Next: Expose Addons Reference⯈](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference)**

***

# Winside API Overview
The Winside API is a collection of functions exposed to a Winsert on the `window.WinsertAPI` object. These functions allow for special functionality for Winserts to perform actions on a user's device outside of the Winsert's own sandbox.

# Reference

### closeSidebar ![Introduced:2023.01](https://img.shields.io/badge/Introduced-2023.01-blue)
`window.WinsertAPI.closeSidebar()`

Will close the Active Winsert's sidebar as if the exit button was pressed.

* **Params:** _none_
* **Returns:** _none_

***

### openLinkInBrowser ![Introduced:2023.01](https://img.shields.io/badge/Introduced-2023.01-blue)
`window.WinsertAPI.openLinkInBrowser(url)`

Will open the given url in the user's default browser. (The sidebar will not be closed)

* **Params:**
  * **url:** <_string_> | The URI the browser will navigate to.
* **Returns:** _none_

***

**[⯇Previous: Injectable Content Overview](https://github.com/Spatchy/Winside/wiki/Injectable-Content-Overview/) | [Next: Expose Addons Reference⯈](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference)**