# SafeAbode.AI

**A face-recognition door-camera prototype built on an NVIDIA Jetson Nano.**

SafeAbode is a real-time door-camera system that captures live video from a USB or CSI camera, runs face detection and recognition on every frame, tracks repeat visitors across days, and logs entry events with timestamped image captures. The entire system runs on-device on a Jetson Nano with no cloud dependency.

This was built during undergrad (September - November 2022) as an exploration of edge inference and computer vision on constrained hardware.

---

## What it does

- **Real-time face detection and recognition** on a live video feed from a USB webcam or Raspberry Pi camera module
- **128-dimensional face embeddings** computed via the `face_recognition` library (dlib-based)
- **Visitor tracking** across days: each detected face is stored with metadata (visit count, first-seen timestamp, dwell time at the door)
- **Persistent face database** serialized to disk so the system remembers visitors across restarts
- **Timestamped image archive**: new dated folders are created automatically, with captures saved as MM_DD_YYYY_HH_MM_SS.jpg
- **Edge inference only**: designed to run entirely on the Jetson Nano with no cloud calls

## Stack

- Python 3.9
- OpenCV (video capture, frame rendering, image saving)
- face_recognition library (face detection + 128-d embedding)
- dlib (under face_recognition)
- NumPy, Pandas, pickle (data handling and persistence)
- NVIDIA Jetson Nano (target hardware)
- gstreamer pipeline for Jetson CSI camera input

## Running the code

Refer to Requirements.txt for the full Jetson Nano setup, Python version, and library installation steps. After setup:

cd Door_camera_face_detection
python3 doorcam.py

Press q to quit, or Ctrl+C in the terminal.

By default the code uses the Jetson CSI camera. To switch to a USB webcam, set USING_RPI_CAMERA_MODULE = False near the top of doorcam.py.

## Privacy notes

This repository does not contain real face data. The captured face image directory (Door_camera_face_detection/dd/) and the serialized face-embedding database (known_faces.dat) are excluded via .gitignore. Both are generated locally the first time you run the code.

If you fork this repo, please respect the same privacy practice for anyone whose face you enroll.

## Notes and limitations

- Undergraduate project; treat it as a working proof-of-concept, not a production deployment
- Recognition accuracy depends on lighting and camera position; was not formally benchmarked against a standard test set
- No GUI for face enrollment; new faces are enrolled simply by being seen on camera

## Future work (originally planned)

- Automated daily email digest with the day's capture archive
- Visitor self-identification interface
- Replacement of dlib-based recognition with a more efficient face-embedding model better suited to Jetson Nano power constraints
