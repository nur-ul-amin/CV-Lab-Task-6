# CV Lab Task 6: Facial Recognition and Edge Detection

This repository contains the deliverables for CV Lab Task 6. The project focuses on building various facial recognition pipelines using state-of-the-art libraries like OpenCV and DeepFace.

## Project Structure

The project is divided into three main Jupyter Notebooks:

### 1. `Untitled97.ipynb` - High-Level Face Recognition with DeepFace
This notebook utilizes the powerful `DeepFace` library to perform fast and accurate facial recognition.
- **Key Features:**
  - Extracts faces from images using DeepFace's backend.
  - Generates facial embeddings using models like `Facenet512` and `VGG-Face`.
  - Calculates the cosine distance/similarity between embeddings to determine if two faces belong to the same person.
  - Automatically downloads missing models and images and displays the analysis results.

### 2. `Untitled98.ipynb` - Basic LBPH Face Recognizer
This notebook implements an initial Local Binary Patterns Histograms (LBPH) Face Recognizer using purely OpenCV.
- **Key Features:**
  - Loads a set of test/train images containing faces.
  - Trains an `cv2.face.LBPHFaceRecognizer_create()` on these labeled samples.
  - Saves the trained model as `face_recognizer.yml`.
  - Predicts the user based on test samples with a calculated confidence score.

### 3. `Untitled99.ipynb` - Complete Facial Recognition Access Control System
This notebook wraps the OpenCV face detection and LBPH recognition into a complete, menu-driven Access Control System.
- **Key Features:**
  - **Menu-Driven Interface:** Offers options to Start Recognition, Re-enroll, Reset System, or Test Camera.
  - **Enrollment Mode:** Actively uses the webcam to capture 80 high-quality face samples of the "Owner" using Haar Cascades. It features real-time quality checks (brightness, contrast, blur).
  - **Training:** Trains the LBPH recognizer based on the captured samples and saves to `owner_face_model.yml`. Configuration is saved in a `.json` file.
  - **Recognition Mode:** Continuously scans the webcam feed. If the "Owner" is recognized within strict threshold limits, it draws a green bounding box; otherwise, it labels the face as "Unknown" in red.
  - **Attendance Logging:** Logs successful owner recognitions with timestamps into `attendance.csv`.

## Dependencies
- OpenCV (`cv2`) and `opencv-contrib-python` (for LBPH module)
- DeepFace (`deepface`)
- NumPy (`numpy`)

## Execution
Run each Jupyter notebook independently to test the individual components of the facial recognition pipeline. For `Untitled99.ipynb`, ensure you have a working webcam connected.
