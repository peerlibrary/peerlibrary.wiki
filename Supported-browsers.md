Currently PeerLibrary aims to support the following versions of browsers:

* Internet Explorer 10
* Firefox ?
* Chrome ?
* Opera ?
* Safari ?
* iOS ?
* Android Firefox ?
* PhantomJS 1.9

_If you know of any other browser or browser version PeerLibrary works with, please add it to the list. If you notice that something does not work on one of above browsers, please [open a ticket](https://github.com/peerlibrary/peerlibrary/issues/new)._

Known limitations of older browsers
-----------------------------------

### Internet Explorer ###

Importing of files in IE < 10 is not supported because of missing features, such as [File](https://developer.mozilla.org/en-US/docs/Web/API/File) and [FileReader](https://developer.mozilla.org/en-US/docs/Web/API/FileReader).

PeerLibrary is a single-page app and requires support for [modifying history](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history) to allow users easy navigation through content. This is not supported in IE < 10. There are workarounds available in [iron-router](https://github.com/EventedMind/iron-router/issues/14), which we will be able to use once we migrate to it, #488.

Optional features
-----------------

_These features can be used, but they need to have a fallback. PeerLibrary has to work without those features supported._

* [Web workers](https://developer.mozilla.org/en-US/docs/Web/Guide/Performance/Using_web_workers)
 * transferring objects without cloning or structured cloning might not be supported in [postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Worker.postMessage) even if there is a web worker support
