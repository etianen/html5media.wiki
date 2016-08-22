html5media API
==============

html5media provides a simple API to allow additional customization and control.

Place any references to the html5media API in a separate &lt;script&gt; tag in the &lt;head&gt;
of your document, after the html5media &lt;script&gt; tag.


Custom flowplayer.swf
---------------------

html5media uses the open-source version of [Flowplayer](http://flowplayer.org/) as a fallback flash player.
If you've got your own commercial license for Flowplayer that you'd like to
use instead, then you can specify alternate versions of the Flowplayer SWF files to use.

```js
html5media.flowplayerSwf = "/path/to/your/flowplayer.swf";
html5media.flowplayerControlsSwf = "/path/to/your/flowplayer.controls.swf";
```


Custom flowplayer configuration
-------------------------------

html5media provides a hook to customise the Flowplayer configuration. You can edit the default flowplayer configuration by defining the following function:

```js
/**
 * This callback should return the updated Flowplayer configuration.
 * The default implementation leaves the generated configuration intact.
 */
html5media.configureFlowplayer = function(element, config) {
    return config;
}
```


Forcing the flash fallback
--------------------------

html5media will normally only use the flash fallback when the browser cannot use a native player. However, it's possible
to force html5media to use the flash fallback globally, or for a specific browser or element.

As a simple case, the following code will force the fallback for all elements in all browsers.

```js
html5media.forceFallback = function(tagName, element) {
    return true;  // Always use the fallback.
}
```

As another example, the following code will only force the fallback for Internet Explorer.

```js
html5media.forceFallback = function(tagName, element) {
    return (/MSIE (\d+.\d+);/.test(navigator.userAgent));
}
```


Custom CSS class names for flash fallback
-----------------------------------------

Target the flash fallback player with custom CSS class names.

``` js
html5media.videoFallbackClass = "html5media-video-fallback";
html5media.audioFallbackClass = "html5media-audio-fallback";
```


Dynamically generated video and audio tags
------------------------------------------

Whenever you create dynamic &lt;video&gt; and &lt;audio&gt; tags using javascript, always call `html5media()`
to create the fallback players for legacy browsers.

```js
createSomeDynamicVideoTags();  // Create the dynamic media tags.
html5media();  // Create fallbacks for legacy browsers.
```