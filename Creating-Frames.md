This guide is intended to familiarize developers with my creation process for YantraFrames.  

This guide is intended to be a high level overview, for technical implementation details please see `YantraFrameLoader.cs`.

You will want to be familiar with the project (including the project breakdown on the wiki [home page](https://github.com/Juwce/SriYantraVR/wiki)) first.

## Mass Production
The entire Sri Yantra meditation animation contains over 100+ individual frames. In order to make creating this many frames less tedious, I created a few techniques for streamlining the frame creation process. If you would like to use/build upon them, here are the techniques I used (I'm sure they could be improved upon):

### MarkerFrame creation
I created a load-from-file system for Marker frames (load function in `YantraFrameLoader.cs`). The file format I used is a csv, with columns 1-3 representing:  

`| timestamp | X position | Y position |`   

To populate this file, I would move the marker in edit mode until it was in the proper position, and log that position in the file.

### FillFrame creation
FillFrames also have a load-from-file system (also in `YantraFrameLoader.cs`). The file format I used is a csv, with columns 1-3 representing:  

`| timestamp | U coordinate | V coordinate |`   

To populate this file, I used the `FillOnClick` script (part of Utilities in the scene) to log UV coordinates to a file and confirm the flood fill works properly at that position.  

`FillOnClick` simply raycasts to where the mouse is pointing in the Game view in Unity, performs the FloodFill algorithm at that place, and logs optionally logs the UV coordinates the fill started from to a file.

### TextureFrame creation
To create the textures I used Photoshop. Any other photo editing tool with layer management should work just as well. I would use the Sri Yantra as one layer, edit a separate layer to get the desired effect, and export the edited layer. I'm not a photoshop expert so forgive me if these instructions are confusing.

_Pro tip: To export a layer without Photoshop automatically cropping/trimming empty space, use File->Export->Layers to Files, and turn 'Trim Layers' off (as of Photoshop CC 2018)._

### Getting the right timestamps, easily
**A not-so-great method:**  
At first I made a tool that would log the time into the meditation track when I pressed a button, and I would manually log timestamps by pressing the button each time a new frame was shown. This process worked but was not totally accurate and took a long time (prone to error, spacing out while pressing a button 100+ times, etc.).

**A much better method:**  
Eventually I noticed the meditation seemed to update at fairly constant intervals. I tried logging timestamps by identifying an sequence, logging its start and end time, and then evenly spacing the timestamps of the frames within the sequence (e.g. if there are 6 animation transitions [frames] between times 2:10 and 2:20 in the meditation, then each frame would have the time 2:10, 2:12, 2:14, 2:16, 2:18, 2:20). This method provided very accurate timestamps and thus is the method I ended up using.