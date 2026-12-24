<p align="left">
<img alt="AppIcon" src="http://i.imgur.com/CrpbUNA.png" width="128px" align="center" />
</p>

# WhichBG

***Locate your macOS wallpapers.***

[**Download the app**](https://github.com/SamPom100/whichbg/blob/master/app/WhichBG.app.zip?raw=true)

I have configured my Mac to rotate wallpaper images from a folder. Occasionally, it turns up an image I don't find tasteful and would like to remove from my collection. However, the folder contains thousands of images and the filenames are of the form `176 - kXFhuJJ.png`, i.e., not very informative. This leaves me no (easy) way to look for these images.

This is where this app comes in. Upon execution, it sits quietly in the status bar. When you click on it, it shows thumbnails of your active and most recently rotated wallpapers. Selecting any thumbnail immediately reveals that wallpaper image file in a Finder window.

> **Updated for modern macOS (Sonoma, Sequoia, & later)**:
> Updated for macOS Sonoma and Sequoia! Modernized to Swift 5 and integrated with the macOS Unified Logging System (`com.apple.wallpaper`) to provide real-time wallpaper rotation tracking and zero-latency UI rendering.

## Open a wallpaper in your own web page

If you run a web page that manages your wallpapers, WhichBG can add a button that opens it. This is off by default. Set the address and restart the app:

```sh
defaults write com.musicallyut.WhichBG SortServer http://your-server.lan
```

The button opens `http://your-server.lan?open=<file name>` in your browser.

## Screenshots

<p align="center">
<img alt="Sits in the status bar" src="http://i.imgur.com/BUGiBMR.png" width="50%" align="center" />
</p>

<p align="center">
<img alt="Double clicking a wallpaper will open it in the Finder" src="http://i.imgur.com/x8Xlnwd.png" width="70%" align="center" />
</p>

## Acknowledgements

This project uses an icon made by <a href="http://www.freepik.com" title="Freepik">Freepik</a> from <a href="http://www.flaticon.com" title="Flaticon">www.flaticon.com</a>, licensed under <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0">CC BY 3.0</a>.
