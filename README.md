# Video Annotation Portfolio — Pedestrian & Vehicle Tracking

I tracked pedestrians and vehicles across video frames in CVAT (Computer Vision Annotation Tool) and exported the annotations from CVAT.

## Problem / Task

A single labeled frame does not tell a model that the person in frame 10 is the same person in frame 50. The task was to draw a bounding box on each pedestrian and vehicle in every frame and keep one tracking ID on the same object from the frame it enters to the frame it leaves.

## Method

1. Opened the sample videos in CVAT.
2. Drew a bounding box around each pedestrian and vehicle.
3. Assigned a tracking ID to each object and kept that ID on the object across frames.
4. Corrected boxes on key frames where the object moved, changed size, or was partly hidden.
5. Played the annotated sequence back to check the boxes and IDs before export.

### Tracking Rules

- One object, one ID. The ID stays on the object for every frame it appears in.
- When an object leaves the frame, its track ends. If a new object enters later, it gets a new ID. IDs are not reused.
- The box follows the object, not the background. If the object moves, the box moves with it.
- Draw the box tight to the visible edges of the object in each frame.

### Occlusion

When one object passes in front of another, part of the object behind is hidden. In that case I box only the visible part and keep the same ID, so the track continues when the object becomes fully visible again. I do not guess the hidden part of the box.

### Temporal Check

After annotating, I play the sequence back at normal speed and step through the frames where objects cross or are partly hidden. I check for three things: the box stays on the object, the ID does not jump to a different object, and no frame is missing a box for a visible object. Any frame that fails is corrected before export.

## Results

The annotated examples below show pedestrian tracking and vehicle tracking in CVAT, with a bounding box and tracking ID on each object.

### What this work shows

- One ID per object for the whole video, never reused after the object leaves.
- ID swap check at crossings: playback and frame stepping where objects cross, so an ID does not jump to the other object.
- Occlusion handling: box the visible part only and keep the same ID until the object is fully visible again.
- Temporal check by playback before export, plus tight boxes on visible edges in each frame.

### Gallery

All 8 screenshots from the `samples/` folder, grouped below. The exported annotation files are listed under Annotation Exports.

<details open>
<summary>Pedestrian Tracking (4 images)</summary>

![Pedestrian annotation sample 1](samples/pedestrian-tracking/Pedestrian_Annotation_Sample_01.png)

Pedestrian tracking in CVAT, sample 1.

![Pedestrian annotation sample 2](samples/pedestrian-tracking/Pedestrian_Annotation_Sample_02.png)

Pedestrian tracking in CVAT, sample 2.

![Pedestrian annotation sample 3](samples/pedestrian-tracking/Pedestrian_Annotation_Sample_03.png)

Pedestrian tracking in CVAT, sample 3.

![Pedestrian annotation sample 4](samples/pedestrian-tracking/Pedestrian_Annotation_Sample_04.png)

Pedestrian tracking in CVAT, sample 4.

</details>

<details>
<summary>Vehicle Tracking (4 images)</summary>

![Vehicle annotation sample 1](samples/vehicle-tracking/Vehicle_annotation_sample_01.png)

Vehicle tracking in CVAT, sample 1.

![Vehicle annotation sample 2](samples/vehicle-tracking/Vehicle_annotation_sample_02.png)

Vehicle tracking in CVAT, sample 2.

![Vehicle annotation sample 3](samples/vehicle-tracking/Vehicle_annotation_sample_03.png)

Vehicle tracking in CVAT, sample 3.

![Vehicle annotation sample 4](samples/vehicle-tracking/Vehicle_annotation_sample_04.png)

Vehicle tracking in CVAT, sample 4.

</details>

<details>
<summary>Annotation Exports (2 ZIP files)</summary>

Exported annotation files from CVAT, as stored in the `annotations/` folder:

- [CVAT_Annotation_pedestrian-tracking.zip](annotations/CVAT_Annotation_pedestrian-tracking.zip)
- [CVAT_Annotation_vehicle-tracking.zip](annotations/CVAT_Annotation_vehicle-tracking.zip)

</details>

## Limitations

- This is a personal practice project on sample videos, not client production work.
- I annotated and checked the sequences myself. There was no second reviewer and no measured agreement or accuracy score.
- The examples show short sample clips. They do not cover every case, such as night scenes, heavy rain, or dense crowds.

## Tools

CVAT.

## Contact

Fajar Irianto — GitHub: https://github.com/FajarIrnt | LinkedIn: https://www.linkedin.com/in/fajar-irianto-1a790a349
