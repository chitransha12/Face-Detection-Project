# Face Detection Project
import cv2
from datetime import datetime

# Camera start
cap = cv2.VideoCapture(0)

# Haarcascade face detection model load
face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")


print("Face detection started. Press 'q' to quit.")

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Gray image convert
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # Face detect
    faces = face_cascade.detectMultiScale(gray, scaleFactor=1.3, minNeighbors=5)

    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 0), 2)
        
        # File name with date-time
        filename = f"face_{datetime.now().strftime('%Y%m%d_%H%M%S')}.jpg"
        cv2.imwrite(filename, frame)
        print(f"Face saved as {filename}")

    cv2.imshow("Face Detection", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()



# Code Explanation 
1. Importing Libraries
import cv2
from datetime import datetime
cv2 → OpenCV library for computer vision tasks.


datetime → Used to get the current time for naming saved images.
2. Starting the Camera
cap = cv2.VideoCapture(0)
Opens the default webcam (0 is the default index).


cap will be used to read frames from the camera.

3. Loading the Face Detection Model
face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")
Loads the Haar Cascade Classifier for detecting frontal faces.


OpenCV provides this pre-trained model for detecting faces quickly.

4. Informing the User
print("Face detection started. Press 'q' to quit.")
Just a user-friendly message so you know the program has started.

5. Main Loop
while True:
Runs continuously until you quit the program.

6. Reading the Frame
ret, frame = cap.read()
if not ret:
    break
cap.read() → Captures a frame from the webcam.


ret is True if the frame is read successfully.


If ret is False, the loop breaks (e.g., if the camera disconnects).

7. Convert Frame to Grayscale
gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
Converts the image to grayscale because face detection works better on single-channel images.

8. Detect Faces
faces = face_cascade.detectMultiScale(gray, scaleFactor=1.3, minNeighbors=5)
scaleFactor → How much the image size is reduced at each scale (1.3 means reduce by 30% each time).


minNeighbors → Minimum number of neighbors needed to retain a detection (higher = less false positives).


Returns a list of (x, y, w, h) coordinates for each detected face.

9. Drawing Rectangles & Saving Images
for (x, y, w, h) in faces:
    cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 0), 2)

    filename = f"face_{datetime.now().strftime('%Y%m%d_%H%M%S')}.jpg"
    cv2.imwrite(filename, frame)
    print(f"Face saved as {filename}")
Draws a green rectangle around each detected face.


Saves the entire frame (not just the face) as an image file.


File name format → "face_YYYYMMDD_HHMMSS.jpg".


10. Show the Output
cv2.imshow("Face Detection", frame)
Displays the webcam feed with rectangles drawn around detected faces.

11. Exit Condition
if cv2.waitKey(1) & 0xFF == ord('q'):
    break
Waits for a key press.


If q is pressed, the loop ends.

12. Cleanup
cap.release()
cv2.destroyAllWindows()
Releases the webcam so it’s free for other programs.


Closes all OpenCV windows.



# Face Detection with OpenCV

This Python project detects faces in real time using your webcam and the Haar Cascade Classifier from OpenCV. When a face is detected, it draws a bounding box and automatically saves the image with a timestamp.

🚀 Features

Real-time face detection using your webcam.

Draws green rectangles around detected faces.

Automatically saves frames containing faces with a timestamped filename.

Simple and lightweight — runs on most systems without GPU.

🛠 Technologies Used

Python 3

OpenCV – For face detection & image processing.

datetime – For naming saved images.

📌 How It Works

OpenCV’s Haar Cascade Classifier is loaded for face detection.

Each webcam frame is converted to grayscale for faster processing.

The model detects faces and returns bounding box coordinates.

Detected faces are highlighted with green rectangles.

If a face is detected, the frame is saved as:
cv2.destroyAllWindows()

face_YYYYMMDD_HHMMSS.jpg
Press q to quit the program.

# Installation & Usage
# Install dependencies
pip install opencv-python

# Run the program
python face_detection.py

Ensure your webcam is connected.
Saved images will be stored in the script’s directory.

# Example Output

When a face is detected:

A green rectangle appears around the face.

The frame is saved automatically.


3 Adjustable Parameters

You can tweak detection settings in:
faces = face_cascade.detectMultiScale(gray, scaleFactor=1.3, minNeighbors=5)

scaleFactor → Lower values detect smaller faces but may increase false positives.

minNeighbors → Higher values reduce false detections.
