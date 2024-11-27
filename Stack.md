## **Stack**
## **Libraries and Technologies Used in ML Service**
The project relies on a diverse set of Python libraries to perform object detection, gender recognition, facial recognition, and related operations. Below is an overview of the key libraries and their roles in the project:

### **Core Libraries**
- **tensorflow (2.18.0)**: Provides support for deep learning models and inference, powering the object, face, and gender recognition components.
- **torch (2.5.1) and torchvision (0.20.1)**: Used for PyTorch-based deep learning models and vision-specific tasks.
- **ultralytics (8.3.27)**: Integrates YOLO models for object detection.
- **deepface (0.0.93)**: Handles facial recognition and analysis.
- **mtcnn (1.0.0)**: Used for face detection with Multi-Task Cascaded Convolutional Networks.

### **Data Manipulation and Processing**
- **numpy (2.0.2)**: Essential for numerical computations and array manipulations.
- **pandas (2.2.3)**: Provides tools for data manipulation and analysis.
- **opencv-python (4.10.0.84)**: Used for image processing tasks like resizing, cropping, and format conversion.
- **pillow (11.0.0)**: Handles image file reading and manipulation.

### **Visualization**
- **matplotlib (3.9.2)**: Creates visual plots to display detection results.
- **seaborn (0.13.2)**: Adds advanced statistical visualizations.
- **rich (13.9.3)**: Provides formatted console output for better visualization during development.

### **Web Framework**
- **Flask (3.0.3) and Flask-Cors (5.0.0)**: Power the REST API for image uploads and processing.

### **Utilities**
- **requests (2.32.3)**: Handles HTTP requests for file downloads and external API communication.
- **tqdm (4.66.6)**: Displays progress bars for long-running operations.
- **psutil (6.1.0)**: Monitors system resources during intensive processing tasks.
- **protobuf (5.28.3)**: Enables communication between machine learning models and other components.

### **Development and Testing**
- **pytest (8.3.3)**: Framework for running automated tests.
- **coverage (7.6.5)**: Measures code coverage during testing.
- **gunicorn (23.0.0)**: Serves the Flask application in production environments.

### **Visualization and Object Detection Enhancements**
- **ultralytics-thop (2.0.10)**: Provides tools for analyzing YOLO-based models.
- **retina-face (0.0.17)**: Additional face detection capability for enhanced recognition.

### **Machine Learning Utilities**
- **keras (3.6.0)**: Provides a high-level API for building and training models, integrated with TensorFlow.
- **opt_einsum (3.4.0)**: Optimizes tensor computations for efficiency.
- **h5py (3.12.1)**: Reads and writes model weights stored in HDF5 format.

### **Additional Tools**
- **aiohttp (3.10.10)**: Supports asynchronous HTTP requests for more responsive interactions.
- **beautifulsoup4 (4.12.3)**: Parses HTML and XML documents, useful for preprocessing image data.
- **colorama (0.4.6)**: Adds colorized terminal output for better debugging.

### **Installing the Libraries**
To set up all dependencies, run:
```bash
pip install -r requirements.txt
