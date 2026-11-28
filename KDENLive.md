
# Software Layout

In Kdenlive, the Timeline is the large area near the bottom of the screen where your video and audio clips are arranged on tracks.    

A typical Kdenlive 19 layout looks like this:    

+----------------------------------+    
| Project Bin      | Clip Monitor  |    
| (your files)     | (preview)     |    
+----------------------------------+    
|                                  |    
|           Timeline              |    
|  Video Track V1                 |    
|  Audio Track A1                 |    
|----------------------------------|    

How to find it    
Project Bin (usually left side): contains your imported video files.    
Clip/Project Monitor (usually top center/right): where you preview videos.    
Timeline (bottom): contains tracks labeled V1, V2, A1, A2, etc.    
If you don't see the Timeline    

Try:    

Click View → Timeline.    
Or View → Layouts → Default.    
You can also press Ctrl + Shift + T on some versions to show/hide the timeline.    
To trim a clip    
Drag a video from the Project Bin onto Video Track V1 in the Timeline.    
Move your mouse to the left or right edge of the clip.    
When the pointer changes shape, drag the edge inward to trim.    


# Video    

## Trim    

In Kdenlive 19, trimming a video is straightforward:    

Method 1: Trim from the Timeline    

Import your video into the Project Bin.    
Drag the video onto the timeline.    
Move your mouse to the beginning or end edge of the clip on the timeline.    
When the cursor changes to a trim icon (it looks like a bracket with arrows), click and drag:    
Drag inward from the start to remove the beginning.    
Drag inward from the end to remove the ending.    
Release the mouse when you've reached the desired point.    

Method 2: Cut Out a Section in the Middle    
Place the playhead at the start of the section you want to remove.    
Press Shift + R (Razor Tool) or select the Razor tool from the toolbar and click the clip.    
Move the playhead to the end of the unwanted section and cut again.    
Select the middle segment and press Delete.    
To close the gap:    
Right-click the gap and choose Remove Space, or    
Enable Spacer Tool and drag clips left.    

Method 3: Set In and Out Points Before Adding to Timeline    
Double-click the clip in the Project Bin.    
In the Clip Monitor:    
Press I to mark the In point.    
Press O to mark the Out point.    
Drag the clip from the Clip Monitor to the timeline.    
Only the selected portion will be inserted.    
If you only want to shorten the final exported video    

Simply trim the clip's start/end on the timeline and export. Kdenlive will render only the visible portion of the clip.    


# Audio    

## Extract Audio from Video and Save to a File    

I found instructions that match Kdenlive 19-era versions.    

To save audio from a video as a separate file:    

Import the video and place it on the timeline.    
Click Render (or Project → Render).    
In the Render window, look for Audio only in the preset/category list.    
Select a format such as MP3, WAV, OGG, or FLAC.    
Choose the output filename and folder.    
Click Render to File.    

If you have already separated the audio from the video, you can still render just the audio track using the same Audio only render preset.    

Can't find "Audio only"?    

In some Kdenlive 19 releases, it's inside the Render dialog under Destination or the Presets panel. A Stack Exchange answer for Kdenlive     states: go to Render and under Destination select Audio only, then choose an audio profile.    

