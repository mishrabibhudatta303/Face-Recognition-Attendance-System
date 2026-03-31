This project is a Face Recognition-Based Attendance System built using Python. It automates attendance marking by detecting and recognizing faces in real time, eliminating manual errors and proxy attendance.

The system uses computer vision techniques for face detection and recognition, along with a database to securely store attendance records.

**🚀 Features**

Real-time face detection and recognition
Automatic attendance marking
Duplicate attendance prevention
User-friendly GUI interface
Secure storage of attendance records
Works under moderate lighting variations

**🛠️ Tech Stack**

Programming Language
Python
GUI
Tkinter
Database
MySQL
Libraries & Tools
OpenCV (Computer Vision)
LBPH (Local Binary Patterns Histogram) – Face Recognition
Haar Cascade Classifier – Face Detection

**⚙️ System Architecture**

Face Detection
Haar Cascade algorithm is used to detect faces from the webcam feed.
Face Recognition
LBPH algorithm is used to train and recognize faces.
GUI Interaction
Tkinter provides a simple interface for user interaction.
Database Management
MySQL stores user data and attendance records.

**❗ Why No API is Used**

This system does not use any external API because:

OpenCV directly handles both image processing and recognition.
Backend and frontend communication is managed internally within Python.
This reduces dependency on external services and improves performance.
