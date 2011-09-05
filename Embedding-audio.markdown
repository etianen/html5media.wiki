Embedding audio
===============

You can embed audio into your page using the following code.

```html
<audio src="audio.mp3" controls preload></audio>
```
    
    
Providing an open-source alternative
------------------------------------

The above code snippet will work in every major browser. However, many open-source
browsers do no recognise MP3 files, and so will be forced to use a Flash plugin
rather than their native player. To allow as many people as possible to use their
native HTML5 player, it's a good idea to provide another version of your audio
using an open-source codec.

To do this, simply upload your file to the excellent [media.io] service, and choose the
**OGG** option. The quality setting is up to you, but higher quality files will take longer
to download.

You can then link to both the MP3 and the the OGG file using the code below.

```html
<audio controls preload> 
    <source src="audio.mp3"></source> 
    <source src="audio.ogg"></source> 
</audio>
```
    
    
Help! My audio won't play!
--------------------------

Audio hosting is tricky, and it's hard to get right first time. Here are a few simple troubleshooting
steps to get things running smoothly.


**Step 1: Check your audio encoding**

Some MP3 files are a bit weird, and won't play properly on the web. You can generally fix this by re-encoding your video
with [media.io] using the **MP3** option.


**Step 2: Ask for help!**

Sometimes nothing works. It's okay, the html5media project has it's own mailing list, where a friendly
developer will be happy to help you out. Just send an email to [html5media@googlegroups.com], and
someone will get back to you as soon as possible.

[html5media@googlegroups.com]: mailto:html5media@googlegroups.com


[media.io]: http://media.io/