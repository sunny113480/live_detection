# Live Fall Detection

A learning project that uses a laptop camera in Google Colab to label
what a person is doing: standing, walking, sitting, lying or possible fall.

## How it works
1. The browser captures frames from the webcam.
2. A pretrained YOLO11 pose model (Ultralytics) finds body points.
3. Simple rules use torso angle, body shape and movement to pick a label.
4. A quick drop from upright to lying is marked as a possible fall.

## How to run
1. Open the notebook in Google Colab.
2. Choose Runtime > Change runtime type > T4 GPU.
3. Run the cells from top to bottom and allow camera access.
4. Keep your whole body in view. Press STOP CAMERA to finish.

## Limitations
- This is a prototype, not a medical or safety device.
- The rules can give false alarms or miss falls.
- It tracks only the largest person in the frame.
- There is no voice alert or notification yet.
- Camera frames are processed on a Google Colab server.

## Built with
Python, Ultralytics YOLO11, OpenCV, NumPy, Google Colab

## License
Ultralytics is offered under AGPL-3.0 or a commercial license.
