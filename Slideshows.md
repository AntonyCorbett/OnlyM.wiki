OnlyM can show slideshows: a sequence of images stored together in a single file with an `.omslide` extension. A slideshow appears as one item in the media list. Once it is playing, you step through the slides with the **Next slide** and **Previous slide** buttons on its card, like a presentation clicker. A slideshow can also play itself, moving to the next slide after a set time ("rolling").

Use a slideshow rather than separate images when the images belong together, for example a scripture that runs over several images, a set of announcements, or pictures to show in a fixed order. You can step through it without picking each image from the list, and it can play itself.

There are two ways to make a slideshow:

* **From OnlyV:** drag the images of a scripture from OnlyV into OnlyM.
* **With OnlyM Slide Manager:** a separate application, installed with OnlyM, for making and changing slideshows from your own images.

## Making a slideshow from OnlyV

When you drag more than one image from OnlyV into the OnlyM window, OnlyM makes a slideshow from them instead of adding them as separate images. It is saved in the media folder and named after the scripture. The first slide fades in and the last slide fades out. The other slides change without fading. The slideshow doesn't play itself: use **Next slide** and **Previous slide**.

To change it later (for example to make it play itself), open it in Slide Manager. It is in the OnlyM media folder.

## OnlyM Slide Manager

Slide Manager is installed with OnlyM but is a separate application. It shows the slides of one slideshow as cards, in order, with the auto-play settings at the top.

### Toolbar

* **New slideshow** starts an empty slideshow.
* **Open slideshow** opens an existing `.omslide` file.
* **Save slideshow** saves the slideshow. It is available when there are unsaved changes, or when the slideshow has never been saved. A slideshow that has never been saved asks for a file name.
* **Save slideshow as...** saves a copy under a new name, then carries on with the copy.
* **Options** lets you choose the language. Restart Slide Manager for the change to take effect.

If there are unsaved changes when you start a new slideshow, open another one or close Slide Manager, it asks whether to save them first.

Slideshows are saved in `Documents\OnlyMSlideManager\Slideshows` by default. The title bar shows the name of the slideshow you are working on, and the status bar shows the number of slides.

### Adding slides

Drag image files from Windows Explorer onto the Slide Manager window. You can also drag a folder: the images directly inside it are added, but not those in its sub-folders. Supported image types are BMP, PNG, JPG/JPEG, WebP and SVG. Other files are ignored.

* Drop them in the drop zone (the narrow gap) to the left of a slide to insert them before that slide.
* Drop them in the drop zone after the last slide to add them at the end. In an empty slideshow, this is where it says "Drag your image(s) here!".

Images are added in the order Windows supplies them, which normally follows the order of your selection. Each new slide is named after its image file and has all four fade options switched on (see [Editing a slide](#editing-a-slide)).

When you save, each image is stored in the slideshow file as a JPEG, scaled to fit within 1920 x 1080 pixels. Images are rotated according to their EXIF orientation information (as set by most cameras and phones). Only the copy in the slideshow is rotated, and your original image files are not changed. Before version 2.7.0.14, Slide Manager overwrote an original JPEG file with a rotated copy when it needed rotating. For the best result, use images with the same shape as the screen (usually 16:9). Other shapes are shown with black bars, as OnlyM shows other images.

The slideshow file holds its own copy of every image, so you can move or delete the original image files afterwards, or copy the slideshow to another computer. From version 2.7.0.14, Slide Manager makes the thumbnail from the copy in the slideshow file when an original image can no longer be found. Earlier versions left such a slide out of the list, so OnlyM showed more slides than Slide Manager. If you reordered the slides in an earlier version, the hidden slides were then removed from the file when you saved.

### Changing the order

Drag a slide card and drop it in the drop zone to the left of another slide to move it before that slide, or in the drop zone after the last slide to move it to the end. The number on each card shows its position.

### Editing a slide

Click a card's **Edit slide** (pencil) button to turn the card over. The back of the card has these settings:

* **Fade in:** the slide fades in when you move *forward* onto it (Next slide, or auto-play).
* **Fade out:** the slide fades out when you move *forward* off it.
* **Fade in (reversing):** the slide fades in when you move *back* onto it (Previous slide).
* **Fade out (reversing):** the slide fades out when you move *back* off it.
* **Dwell time (secs):** how long this slide stays on screen when the slideshow plays itself. Leave it empty to use the slideshow's dwell time (see below).

When you change slides, the outgoing slide's fade-out setting and the incoming slide's fade-in setting for that direction are combined:

| Outgoing slide fades out | Incoming slide fades in | What you see |
|---|---|---|
| Yes | Yes | The slides crossfade |
| Yes | No | The outgoing slide fades out, then the new slide appears |
| No | Yes | The new slide fades in |
| No | No | The slide changes immediately |

The speed of the fades is set in OnlyM (Settings => Images => Fading Speed). Click **Return** to turn the card back.

To delete a slide, click its **Delete slide** button.

### Auto-play settings

These settings apply to the whole slideshow:

* **Auto-play:** the slideshow plays itself ("rolls"), moving to the next slide when the dwell time is up. You can still use Next slide and Previous slide while it rolls.
* **Dwell time (secs):** how long each slide stays on screen, unless the slide has its own dwell time. If it is empty or less than 1 second, 10 seconds is used.
* **Loop:** after the last slide, the slideshow goes back to the first slide and carries on.
* **Auto-close:** after the last slide's dwell time, the slideshow closes itself.

Loop and Auto-close only apply when Auto-play is ticked, and Slide Manager disables them otherwise. They also exclude each other, because a slideshow that loops never reaches the end to close. While one is ticked, the other is disabled. If a slideshow has both ticked (possible with earlier versions of Slide Manager), both stay enabled so you can untick one. OnlyM treats such a slideshow as looping.

A rolling slideshow with neither Loop nor Auto-close ticked stops on its last slide, which stays on screen until you stop it.

### Using the slideshow in OnlyM

A slideshow file is used like any other media file. Either save it in the OnlyM media folder (or one of its [[calendar folders|Calendar Folders]]), or drag the `.omslide` file onto the OnlyM window, which copies it to the media folder.

To change a slideshow that is already in the media folder, open it from there in Slide Manager and save it. OnlyM shows the new version the next time the slideshow is started.

## Showing a slideshow in OnlyM

In the media list, a slideshow's thumbnail is its first slide, and its card says how many slides it has, e.g. "(contains 6 slides)", or "(contains 6 rolling slides)" for one that plays itself.

* **Play** shows the first slide.
* **Next slide** and **Previous slide** (the step-forward and step-back buttons) appear on the card while the slideshow is showing. The card also shows the position, e.g. "Slide 3 of 6", or "Rolling slide 3 of 6".
* On the **last slide**, Next slide is unavailable, unless the slideshow loops, in which case it goes back to the first slide. In the same way, on the **first slide** Previous slide is unavailable unless the slideshow loops, in which case it goes to the last slide.
* **Stop** fades the slideshow out.

A slideshow is shown like an image. Starting another image or a video closes it, and you can play an audio item while a slideshow is showing.

A slideshow loops only if both Auto-play and Loop are set. From version 2.7.0.14, OnlyM follows this rule. Earlier versions also looped a slideshow without Auto-play if its file still had Loop set from before Auto-play was switched off. On such a slideshow, Next slide on the last slide went back to the first slide instead of being unavailable.

### Remote control

With [[Remote Control]], the remote's **Next** and **Previous** buttons step through the slides of the slideshow on screen. At the last slide (or the first, for Previous) they move on to the next (or previous) item in the media list, unless the slideshow loops. The remote shows the slide position, e.g. "Slide 3 of 6". For apps, the remote control API reports the number of slides, the current slide and whether the slideshow rolls and loops. See [[Remote Control]] for details.
