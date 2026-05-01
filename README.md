Bird Detection with Temporal Context using YOLOv7

Investigating whether temporal information improves object detection accuracy in time-lapse wildlife imagery using YOLOv7.


Overview

This project explores how incorporating temporal data across image sequences affects object detection performance in ecological monitoring.

Standard YOLO-based approaches operate on individual frames. This project extends that by leveraging temporal relationships between frames to improve detection consistency and accuracy.


My Contribution

Implemented object detection pipeline using YOLOv7
Designed method to incorporate temporal context across frames
Evaluated performance against single-frame baseline
Analysed results and trade-offs

Baseline

YOLOv7 applied to individual images


Temporal Method

Tested the effects of using images 24h apart to determin mobement based on positions of shadows.
