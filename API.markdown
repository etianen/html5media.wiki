html5media API
==============

For complex use cases, html5media provides a simple API to allow additional customization and control.

In all cases, place any references to the html5media API in a separate &lt;script&gt; tag in the &lt;head&gt;, after
the html5media &lt;script&gt;.


Custom flowplayer.swf
---------------------

html5media uses the open-source version of [Flowplayer](http://flowplayer.org/) as a fallback flash player.
If you've got your own commercial license for Flowplayer, with your own custom branding, that you'd like to
use instead, then you can specify alternate versions of the Flowplayer SWF files to use instead of the bundled
ones.

```js
html5media.flowplayerSwf = "/path/to/your/flowplayer.swf";
html5media.flowplayerControlsSwf = "/path/to/your/flowplayer.controls.swf";
```


Forcing the flash fallback
--------------------------

Normally, html5media will only use the flash fallback when the browser cannot use a native player. Sometimes,
however, you might want to force the flash fallback if a particular browser has a buggy html5 implementation.

As a simple case, the following code will force the fallback for all elements in all browsers.

```js
html5media.forceFallback = function(tagName, element) {
    return true;  // Always use the fallback.
}
```

As another example, the following code will only force the fallback for Internet Explorer.

```js
html5media.forceFallback = function(tagName, element) {
    return $.browser.msie; // Use jQuery to detect Internet Explorer.
}
``` 


Dynamically generated script tags
---------------------------------

If you use javascript to create lt;video&gt; and &lt;audio&gt; elements after the page has loaded, you need
to prompt html5media to create the flash fallback for legacy browsers by calling `html5media()`.

```js
createSomeDynamicVideoTags();
html5media();  // Create fallbacks for legacy browsers.
```