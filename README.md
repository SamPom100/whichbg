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

## Upscale a blurry wallpaper

WhichBG can send a wallpaper to your own upscale server. This is off by default. To turn it on, set the server address and restart the app:

```sh
defaults write com.musicallyut.WhichBG UpscaleServer http://your-server.lan
```

An **Upscale** button then shows on each wallpaper that the server knows. It changes to **Review upscale** when the new copy is ready, and opens the server in your browser. WhichBG sends only file names.

The server must answer `POST /api/wallpapers` and `POST /api/wallpapers/upscale`. Both take `{"names": ["file.png"]}` and return `{"wallpapers": {"file.png": "ready"}}`. The states are `ready`, `upscaling`, `review`, `replacing`, `failed`, and `null` for an unknown file. Plain HTTP works for `.local` and `.lan` names.

## Screenshots

<p align="center">
<img alt="Sits in the status bar" src="http://i.imgur.com/BUGiBMR.png" width="50%" align="center" />
</p>

<p align="center">
<img alt="Double clicking a wallpaper will open it in the Finder" src="http://i.imgur.com/x8Xlnwd.png" width="70%" align="center" />
</p>

## Acknowledgements

This project uses an icon made by <a href="http://www.freepik.com" title="Freepik">Freepik</a> from <a href="http://www.flaticon.com" title="Flaticon">www.flaticon.com</a>, licensed under <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0">CC BY 3.0</a>.
