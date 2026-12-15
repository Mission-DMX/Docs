---
title: Auto Tracker vFilter
layout: default
---
# Auto Tracker vFilter

The Auto Tracker vFilter follows a subject (anything a YOLOv8 model can recognise) with
a camera and drives one or more moving heads so the beam stays on them. The node exposes
three outputs — `minimum_brightness`, `Tracker0_Pan`, `Tracker0_Tilt` — that you can
route into whatever scene fades your light up when the subject is in frame.

## Where the configuration lives

The node-editor settings dialog on the filter page is intentionally minimal — one
disabled tracker-count spinbox and a note telling you where the real configuration
happens.

![The Auto Tracker node-editor dialog only tells you to open the player widget.](images/autotracker_nodeeditor.png "Auto Tracker node-editor dialog")

1. The Auto Tracker's camera, crop, detection and light calibration all live in the
   **Auto Track Dialog** that appears in the show-UI widget inventory. Add that widget
   to one of your pages and open it to configure the filter.

## The Auto Track Dialog

The Auto Track Dialog is a tabbed window; each tab configures one part of the pipeline.
Walk through them in order the first time.

### Sources

![The Sources tab — webcam and video-file buttons, with the live preview below.](images/autotracker_sources.png "Sources tab")

1. **Open default Webcam** — opens a small dialog that lets you pick which webcam
   index to use (0 … 4). Selecting one starts a preview in the area below.
2. **Load Video File** — pick an MP4 to replay instead of a live camera. Useful for
   iterating on cropping, detection and calibration without needing someone on
   stage.

WebRTC streams are also supported by the underlying source loader.

### Settings

![The Settings tab — crop line edit and the per-filter settings dictionary.](images/autotracker_settings.png "Settings tab")

1. **Crop** — the current crop region as a `(x1, x2, y1, y2)` string. You can edit
   it here if you need more precision than the Crop tab's sliders allow.
2. **confidence_threshold** — the minimum confidence a detection needs for the
   tracker to react to it. `0.25` is the default. Lower numbers track more
   aggressively but pick up more false positives.

The other rows (`Setting2`, `trackercount`, …) are either placeholders or state that
the Auto Track Dialog maintains on your behalf — you normally don't need to touch
them. Click **Save** to write any edits into the filter configuration.

### Crop

![The Crop tab — four sliders that trim the region fed to detection.](images/autotracker_crop.png "Crop tab")

1. Four horizontal sliders from top to bottom control how many pixels to trim off
   the **left**, **right**, **top** and **bottom** of the camera frame. The preview
   area below the sliders shows the cropped region overlaid on the raw frame; the
   dimmed overlays mark what will be excluded. Use the crop to limit detection to
   the stage and ignore the audience.

### Detect

![The Detect tab — a Detection Switch checkbox over the preview area.](images/autotracker_detect.png "Detect tab")

1. **Detection Switch** — toggles inference on the cropped frame.
   Bounding boxes appear around detected objects. The detection with the highest
   confidence is the one the tracker follows; everything else is drawn for
   reference but ignored. Switch this off while you are calibrating the lights so
   the moving heads don't chase other movements.

### Lights

![The Lights tab — corner buttons, Frame and Calibrate, then three pan/tilt/brightness sliders.](images/autotracker_lights.png "Lights tab")

1. **Top Left / Top Right / Bottom Left / Bottom Right** — record the four
   corners of the usable stage area as pan/tilt coordinates for the assigned
   moving head. Drag the sliders below (see 4) until the beam lands on the
   relevant corner, then click the matching button to store that pan/tilt pair.
2. **Frame** — sweeps the beam around the four stored corners once, so you can
   check the resulting frame is right before you commit to it. Repeat until the
   frame fully encloses the area where your subject will move.
3. **Calibrate** — walks the beam through a 5×5 grid inside the frame you set
   with the four corners. For each point the beam moves, and you click on the
   preview area where the beam actually lands. When the grid is done, the
   resulting pixel ↔ pan/tilt pairs are stored as a homography that converts
   image coordinates (where a detection shows up in the camera) to the pan/tilt
   the light needs to send the beam there.
4. **Pan / tilt / brightness sliders** — four horizontal sliders used to park
   the beam while you set the corners, and to manually move the light during
   setup. From top to bottom they control: pan, tilt, brightness, and a fourth
   slider reserved for future use.

Clicking in the preview area while calibration is **not** running sends the beam to
whatever pan/tilt corresponds to that pixel — useful for sanity-checking the
calibration without going back to the Detect tab.

## Running the tracker

1. Make sure the Sources tab has a live camera or a video file playing.
2. Set the crop (Crop tab) so only the stage is visible.
3. Set the frame (Lights tab) and run Calibrate so the image → pan/tilt map is
   accurate.
4. Go to the Detect tab, flip the Detection Switch on. The vFilter's
   `Tracker0_Pan` / `Tracker0_Tilt` outputs will update with the pan/tilt for the
   highest-confidence detection; `minimum_brightness` reflects whether a usable
   detection is in frame, so you can wire it into a brightness mixer to fade the
   beam out when there is nothing to follow.

