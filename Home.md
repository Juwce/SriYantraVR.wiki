# Overview
This Wiki aims to familiarize developers with the project and to hopefully explain some of its nuances that are not easily understood from the code/Unity project. This was my first time using Unity (a learning project), so there may be some unconventional design decisions or techniques that I used -- I did do my best however to keep things clean and nicely organized.

# Setup
The project comes ready to build minus the audio track for the meditation. The animation is timed to the audio track in [this video](https://www.youtube.com/watch?v=_3EoRFDzDoU). You can download the audio for personal use using any YouTube audio downloader such as [this one](http://www.listentoyoutube.com/). You should then add the audio track to the GameObject named _AudioSource_ in the main scene (World -> Sri Yantra -> AudioSource). Once you do that, everything should be ready to go.

# Creating and Modifying Animations
Please refer to the [guide](https://github.com/Juwce/SriYantraVR/wiki/Creating-Frames). You will want to be familiar with the project (including the project breakdown below) first.

# Technical Breakdown

The project is made up of a VR camera system from [Unity's VR Samples](https://assetstore.unity.com/packages/essentials/tutorial-projects/vr-samples-51519), a [Sri Yantra texture](https://i.imgur.com/XZLfDO0.png), and an animation system.

The animation system is relatively simple. `YantraAnimator.cs` takes `YantraFrames` and plays them one-by-one based on their timestamp. A frame is shown when the supplied audio track reaches the timestamp of the frame. When the a new frame is shown, the previous one is hidden. The meditation is currently made up of the following YantraFrames and GameObjects:

## Frame Types

### LayeredFrame
Displays multiple frames at once.  
  
[link to example](https://i.imgur.com/QBzCTrf.png) (red background is a TextureFrame, red circle is a MarkerFrame)

### MarkerFrame
Places a marker (GameObject) at specified XY coordinates.

[link to example](https://i.imgur.com/MvEuYyH.png) (red circle is the marker)

### FillFrame
Flood fills (i.e. paint bucket tool) a texture starting from specified UV coordinates. I use this to quickly fill areas of the Sri Yantra without having to manually create/hold in memory a texture for it.

[link to example](https://i.imgur.com/HDeF8ZT.png) (red petal was flood filled) 

### TextureFrame
Replace the texture of a renderer with another texture. I commonly use this when flood fill would be too resource intensive (e.g. large area to fill).

[link to example](https://i.imgur.com/7WgmUMS.png) (red is the texture)  

### EmptyFrame
Shows nothing. Used when you want to show the scene in its default state (the animation system will hide the last frame shown, then show this one which contains nothing).

## GameObjects
### Sri Yantra  
Holds the Sri Yantra texture and animator scripts.  
### Sri Yantra -> Background
Used by texture frames shown behind the Sri Yantra.  
### Sri Yantra -> Foreground 1, Foreground 2  
Used by texture frames shown in front of the Sri Yantra.  
### SriYantra -> AudioSource 
Meditation audio track.  
### SriYantra -> Overlay -> Markers  
Markers used for marker frames (for showing markers on the SriYantra).  
### SriYantra -> Overlay -> FillLayer  
Holds the renderer used by fill frames (for performing flood fill).  

## Scripts Overview

### MouseTools folder
These scripts mimic Unity's [VR Samples](https://assetstore.unity.com/packages/essentials/tutorial-projects/vr-samples-51519) scripts `VRInput.cs`, `VRInteractiveItem.cs`, `VREyeRaycaster.cs` so that the mouse cursor can be used for input if you are away from your headset.

### TextureTools folder
These scripts contain the various texture modification tools (fading in and out, flood filling, etc.) used to create parts of the meditation animation.

### YantraScripts folder
Contains everything related to the animation system.  
`YantraAnimator.cs` - play, pause, reset the animation, and more  
`YantraFrames.cs` - frame classes played by the animator  
`YantraFrameLoader.cs` - frame creation is done here  
`YantraController.cs`- connects the interface to the animator  


