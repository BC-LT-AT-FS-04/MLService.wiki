#  **Purpose**

# **What is ML Service?**

## **Overview**
This project leverages machine learning models to recognize objects, genders, and faces in images. It is a Python-based solution incorporating various technologies and libraries for visual content analysis.

---

## **Key Features**
1. **Object Recognition**:
   - Identifies and labels objects in images using models like YOLO.
2. **Gender Detection**:
   - Classifies the gender of people detected in an image using DeepFace.
3. **Face Recognition**:
   - Detects and analyzes faces in images.

---

## **Project Structure**
### **Directories**
- **`common/`**: Contains shared functions and utilities.
- **`controllers/`**: Defines controller logic for interacting with models.
- **`models/`**:
  - Subdirectory `Recognizer/`: Includes files and models for recognition, such as:
    - `classes_mobilenet.json`: Labels for MobileNet.
    - `yolo11n.pt`: Pre-trained YOLO model.
    - `GenderRecognizer.py`: Logic for gender classification.
    - `FaceRecognizer.py`: Handles facial recognition.
  - Other related scripts.
- **`routes/`**: Defines API routes (e.g., endpoints to upload and process images).
- **`services/`**: Contains services integrating controllers and model logic.
- **`tests/`**: Unit tests to ensure code quality.
- **`uploads/`**: Temporarily stores uploaded user images.
- **`utils/`**: Utilities for configuration and additional tools.

---

### **Key Files**
- `requirements.txt`: Lists necessary dependencies, including libraries like TensorFlow, Flask, and OpenCV.
- `Dockerfile` and `docker-compose.yml`: Files for deploying the project in Docker containers.
- `.env`: Environment variables for project configuration.

---

## **Requirements**
### **Dependencies**
Install dependencies by running:
```bash
pip install -r requirements.txt