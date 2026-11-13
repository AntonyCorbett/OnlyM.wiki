If you use OnlyM alongside JW Library® on the same media display (TV or projector), the two applications compete for that display. OnlyM has no special integration with JW Library, but these tips help:

* Turn off **Settings => Display => Permanent backdrop**. Otherwise OnlyM's black backdrop stays on the media display and covers JW Library's media window (e.g. the year text or countdown timer) even when OnlyM isn't showing anything. You can turn on **Include "Blank Screen" item** if you still want a way to blank the screen.
* Stop OnlyM media before starting media in JW Library, and vice versa.
* Avoid opening or dragging other windows onto the media display while JW Library's media window is showing (see below).

## JwlMediaWin

[[JwlMediaWin|https://github.com/AntonyCorbett/JwlMediaWin]] is a separate utility that makes JW Library's media window behave better alongside other media applications such as OnlyM. It is compatible with the current version of JW Library for Windows.

## Technical note on the JW Library media window

This behaviour was first noted in July 2018 (JW Library for Windows version 10.4.24257) and is unchanged in the current version.

JW Library is a Windows UWP app. UWP apps have an optional "full-screen" mode. You can see this by opening JW Library and pressing SHIFT+WIN+ENTER: JW Library becomes full-screen with no title bar. Press SHIFT+WIN+ENTER again to toggle back. In this mode, the application automatically minimises when another application is brought to the front on the same monitor (this is apparently a tablet-friendly feature, but it isn't disabled by turning tablet mode off).

When its media window (e.g. the year text or a video) is displayed, JW Library uses this full-screen mode. So if you open another window on that monitor, or even drag a window onto it from another monitor, the JW Library media window minimises - Windows assumes you want to show something else and moves it out of the way. Take care!

"JW Library" is a registered trademark of Watch Tower Bible and Tract Society of Pennsylvania.