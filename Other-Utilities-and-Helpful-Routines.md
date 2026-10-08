As well as Figure Maker, there are a number of other useful routines available.

## Figure Utilities

Check whether your figure or image is colour blind safe using this simple utility. Select _Figure Utils > Check Color Blindness_. It will generate a montage of the eight different color blindness simulations available in ImageJ.

Also in this menu, there is a tool to help calculate the grout for montages. Select _Figure Utils > Montage Sizing Helper_.

## Blind Analysis

Takes a directory of TIFFs, strips the label from them and saves them with a blinded name. A tab separated text file called `log.txt` is created to log the association between the original file and the blinded copy. Works on TIFF only.

## ELN Saver

This is a simple utility to save a version of the file you are viewing in Fiji/ImageJ to put in your electronic lab notebook.
A png version or low-res movie of the file you are looking at is saved to the Desktop with a unique name.
A text file is saved to explain the filename(s). 

## Movie Annotation

### Add arrows to a movie

Add arrows to movies to highlight and track an object of interest. Unlike other scripts out there, this one places an arrowhead in a fixed orientation/distance from the object and allows annotations in any frame (not _all_ frames).

### Time Stamping

Irregular Time Stamps - adds timestamps to movies, formatting them in hh:mm or mm:ss. Unlike other versions, negative times are allowed and the time intervals do not have to be regular. Requires a new line separated text file of times.

### Retrieve time stamps from a file (or directory of files)

This routine will save the time stamps as a csv together with the slice, channel, frame etc. To use this as input for Irregular Time Stamps, the final column needs to be taken with only one time per frame (i.e. requires some wrangling).


--

## qUtils - Other utilities

In _qUtils_ there are some other utility macros that we use in the lab.


### nd2 to TIFF

To convert all nd2 files and save them as TIFF select _qUtils > nd2 Save As Tiff_.
It will work on all nd2 files in the folder and any subfolders.
Select the option for series/multipoint if you have those nd2 files.

This routine probably works on other formats that are opened by Bio-Formats, but we haven't tested them extensively.

### Log my best images

Maybe you like to open a whole directory of images, look through them, closing the bad ones and leaving the good ones open?
Perhaps you want to grab the list of good images so that you can come back to it later?
Well, _Print Titles Of Nice Images_ does this for you.
It doesn't guarantee that your images will actually be nice though...

### Stack Auto Contrast

Are you tired of hitting command + shift + C and then clicking auto? For every channel?
This simple macro does it for you!
It uses the current slice/frame to do the auto contrast.

### Stack Auto Contrast All

Want to do auto contrast on every channel for every image or stack you have open?
Use this macro.
Note that it uses the mid-stack, mid-movie image for each channel to do the auto-contrast.

### Crops in space and time

This routine will let you take a box or full frame, for a contiguous range of channels, frames and/or slices and save it.
The save is either destructive or not.

### Propagate min/max

If you open a bunch of images, you can set the min/max of all channels (or just the currently active channel) in all the other images. Saves the hassle of clicking set and selecting checkboxes and pressing OK.

### Set all to grey (or gray!)

If you open a bunch of images, sometimes you just want to set all channels to grayscale or just the active channel, but do so for all open images. These macros let you do that. Note that, if the images are composite, they are changed to color or grayscale view. So if you'd like to change the active channel to grey in all images as a LUT of the channel and maintain the composite view, this won't help you!