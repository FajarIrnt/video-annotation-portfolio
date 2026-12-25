# Video Annotation Portfolio — Pedestrian & Vehicle Tracking

I tracked pedestrians and vehicles across video frames in CVAT (Computer Vision Annotation Tool) and exported the annotations from CVAT.

## Problem / Task

A single labeled frame does not tell a model that the person in frame 10 is the same person in frame 50. The task was to draw a bounding box on each pedestrian and vehicle in every frame and keep one tracking ID on the same object from the frame it enters to the frame it leaves.

## Method

1. Opened the sample videos in CVAT.
2. Drew a bounding box around each pedestrian and vehicle.
3. Moved frame by frame and adjusted each box to follow the object.
4. Checked the tracks for ID switches, missing boxes, and wrong labels.
5. Exported the annotations from CVAT in ZIP format.

### Tracking Rules

- One object keeps one tracking ID for the whole video. I did not reuse an ID for a different object.
- When two objects cross paths, I followed each object through the crossing and checked that the IDs did not swap.
- A new object entering the frame gets a new ID. An object that leaves the frame ends its track there.
- Each box stays tight to the visible edges of the object in that frame.

### Occlusion Handling

- When another object partly covers the tracked object, I boxed only the visible part and kept the same ID.
- When the object is fully hidden for a short time and then reappears in the expected place, I kept the same ID and marked the hidden frames as occluded instead of starting a new track.
- When I could not tell whether the reappearing object was the same one, I ended the old track and started a new ID rather than guess.

### Temporal Check

After annotating, I played each track back and checked:

- The box follows the object without jumping to a different object.
- The ID stays the same across the whole track, with no switches at crossings.
- No frame is missing a box while the object is visible.
- Box size changes smoothly as the object moves closer or farther away, with no sudden jumps.

## Results

- Pedestrian tracking sample annotated in CVAT, with bounding boxes and tracking IDs checked frame by frame.
- Vehicle tracking sample annotated in CVAT, with bounding boxes and tracking IDs checked frame by frame.
- CVAT annotation exports saved in this repository in ZIP format.

### Annotation Examples

![Pedestrian Tracking Example](samples/pedestrian-tracking/Pedestrian_Annotation_Sample_02.png)

![Vehicle Tracking Example](samples/vehicle-tracking/Vehicle_annotation_sample_01.png)

## Limitations

- This is a small practice project with sample videos. It shows how I track objects and check IDs. It is not production-scale video annotation.
- I annotated and checked the data myself, so there was no second annotator to compare against.
- Fully hidden objects are a judgment call. Where identity was unclear, I started a new track, which can split one object into two tracks.

## Tools

- CVAT (Computer Vision Annotation Tool)
- GitHub

## Contact

Fajar Irianto — GitHub: https://github.com/FajarIrnt | LinkedIn: https://www.linkedin.com/in/fajar-irianto-1a790a349
