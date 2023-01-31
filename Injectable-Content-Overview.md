[⯇Previous: The Manifest File](https://github.com/Spatchy/Winside/wiki/The-Manifest-File/) | [Next: Winside API Reference⯈](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference)

***

# Injectable Content Explanation
The injectable content consists of all the files in your Winsert's source other than the `manifest.json` file. Injectable content can consist of up to 3 types of files: CSS Stylesheets, JavaScript payloads and, less commonly, an HTML document in the case of making a standalone Winsert that does not rely on an existing web page.

# CSS Stylesheets
There is nothing special about the CSS used in Winside compared to how it would be used normally on a web page. The CSS is inserted by Winside and runs as if it were natively part of the page. CSS can be used to adjust the page so it displays correctly in a thin sidebar. If you wish to inject multiple CSS files, simply add them to the `styles` array in your `manifest.json` see [The Manifest File Documentation](https://github.com/Spatchy/Winside/wiki/The-Manifest-File/) for more information.

> **Hint:** If you are attempting to modify an existing page, it will be useful to know the class and ID names used by that page. You can find out this information in the Elements tab of the dev tools in both Winside and your web browser.

# JavaScript payloads
Unlike the CSS Stylesheets, the JavaScript payloads injected by Winside do have some special behaviour.
### Winside API
The first of these behaviours is the the Winside API. 

See the [Winside API Reference](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference/) for a full breakdown of API features.

***

[⯇Previous: The Manifest File](https://github.com/Spatchy/Winside/wiki/The-Manifest-File/) | [Next: Winside API Reference⯈](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference)