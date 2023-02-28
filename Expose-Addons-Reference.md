**[⯇Previous: Winside API Reference](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference/) | [Next: Bundling, Installation and Running⯈](https://github.com/Spatchy/Winside/wiki/Bundling-Installation-and-Running)**

***

# Addons Overview
Addons are a collection of special options that can be optionally exposed in a Winsert by passing specific strings in the `exposeAddons` array in the Winsert's `manifest.json`. These options are intended to give a Winsert access to certain additional data in various ways: both through the `window.Winside.addons` object and by injecting CSS and JavaScript directly at runtime.

# Reference
### `winsideAssets` ![Introduced:2023.01](https://img.shields.io/badge/Introduced-2023.01-blue) ![Broken:2023.01](https://img.shields.io/badge/Broken-2023.01-yellow) ![Fixed:2023.02](https://img.shields.io/badge/Fixed-2023.02-green)
**Purpose:** This option exposes assets used by Winside itself so they are available for use in Winserts. This includes the logo vector and the [Questrial font](https://fonts.google.com/specimen/Questrial).
* Exposed on `window.Winside.addons.winsideAssets`:
  * `.logoSvg`: <_svg xml string_> | A string containing the XML data for an SVG vector image of the Winside logo. The string has been modified to replace inline styles with CSS class names for use with the injected companion stylesheet.
    * Usage: 
      ```JavaScript
      // Inserts logo into parent element with the ID #container:
      const container = document.getElementById("container")
      container.innerHTML = window.Winside.addons.winsideAssets.logoSvg
      ```
  * `.questrialFont`: <_binary string_> | A string containing the raw binary data of the Questrial font, for use with the [FontFace API](https://developer.mozilla.org/en-US/docs/Web/API/FontFace/FontFace)
    * Usage:
      ```JavaScript
      const questrial = new FontFace(
        "Questrial",
        window.Winside.addons.winsideAssets.questrialFont
      )
      document.fonts.add(questrial)
      // 'Questrial' can now be used in the document via CSS etc.
      ```
      ```CSS
      p {
        font-family: 'Questrial', sans-serif
      }
      ```
* auto-injected content:
  * SVG logo companion CSS:
    * Usage:
     _**Passive** -  applies automatically when using the logo svg_

***

**[⯇Previous: Winside API Reference](https://github.com/Spatchy/Winside/wiki/Winside-API-Reference/) | [Next: Bundling, Installation and Running⯈](https://github.com/Spatchy/Winside/wiki/Bundling-Installation-and-Running)**