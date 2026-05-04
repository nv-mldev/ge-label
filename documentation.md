# GE-Label-Inspection System Documentation

This document provides a detailed explanation of the GE-Label-Inspection system, a system that uses a mobile phone to capture images of labels, sends them to a desktop for processing, and displays the results in a web application.

## System Architecture

The system is composed of three main components:

1.  **Mobile Application (`GE_app.apk`):** A mobile application is used to capture images of the labels. This provides flexibility and allows the user to easily capture images from different angles.
2.  **Vision Backend:** A Python-based backend that receives the images from the mobile application, performs the inspection, and sends the results to the web application.
3.  **Web Application:** A React-based web application that displays the results of the inspection in real-time.

## Workflow

The following diagram illustrates the workflow of the system:

```
+-------------------+      +----------------------+      +------------------+
| Mobile            |      |                      |      | Web              |
| Application       +----->+ Vision Backend       +----->+ Application      |
| (Image Capture)   |      | (Image Processing)   |      | (Results Display)|
+-------------------+      +----------------------+      +------------------+
```

### 1. Image Capture (Mobile Application)

The inspection process begins with the mobile application. The user captures an image of a label using the mobile phone's camera. The captured image is then sent to the Vision Backend via a Socket.IO connection.

### 2. Image Processing (Vision Backend)

The Vision Backend is the core of the system. It's a Python application that uses several computer vision and deep learning libraries to perform the inspection. The backend is containerized using Docker, which makes it easy to deploy and manage.

The backend performs the following steps:

1.  **Image Reception:** The backend listens for incoming images from the mobile application on a Socket.IO connection.
2.  **Image Preprocessing:** Before processing, the images are preprocessed to improve their quality and correct for any distortions. This includes:
    *   **Quality Check:** The `check_quality_sobel` function is used to check the quality of the image using the Sobel operator.
    *   **Image Registration:** The `register_image` function is used to align the captured image with a master image to correct for rotation and scaling.
3.  **Inspection:** The inspection process is divided into three sections:
    *   **Traveler Card Processing:** The `process_traveller` function is used to process the traveler card. It decodes the barcode to extract the serial and model numbers and matches them with the provided model number.
    *   **Zone Inspection:** The `process_zone` function is used to inspect a specific zone of the product. It dynamically imports a module based on the `model_family`, `dcatno`, and `zone_num` to perform the inspection.
    *   **Label Inspection:** The `process_label` function is used to process the labels. This is the most complex part of the inspection and it involves two main steps:
        *   **Template Matching:** The `template_matching` function is used to verify the presence and correctness of logos and other graphical elements on the labels. It uses the `cv2.matchTemplate` function from OpenCV to find the best match for a set of template images in the label image.
        *   **OCR (Optical Character Recognition):** The `ocr_extract_match` function is used to extract and verify the text on the label. It uses the `PaddleOCR` library to perform the OCR, and it includes several text correction and normalization steps to improve the accuracy of the results.
4.  **Response:** After the inspection is complete, the backend constructs a response object containing the results of the inspection (e.g., match, defect, message, etc.) and sends it to the web application via Socket.IO.

### 3. Results Display (Web Application)

The web application is a React-based application that displays the results of the inspection in real-time. It uses a `DataTable` component to display the inspection results in a table, and it uses a `ReactApexChart` component to display a pie chart of the passed and failed inspections. The web application also includes a modal for viewing the captured and result images, and it allows the user to download a PDF report of the inspection results.

---

## Template Matching and Teaching Process

The "teaching" process in the GE-Label-Inspection system is a configuration-driven approach, where users define the ground truth for labels, explicitly dividing content into graphical (logos) and textual elements.

### 1. How the Label is Divided

The `vision_backend/main.py`'s `process_label` function differentiates between two main types of content on a label for inspection:

*   **Logos and Graphics:** These are handled by the `template_matching` function in `template_module.py`. This mechanism is used to verify static graphical elements, such as company logos, certification marks (e.g., CE, UL), or other non-textual symbols.
*   **Text Content:** This is managed by the `ocr_extract_match` function in `ocr_module.py`. This component is responsible for reading and validating all textual information present on the label.

### 2. Where the Templates are Stored

Templates are stored as simple image files within a specific, hierarchical directory structure. This organization enables the system to dynamically load the appropriate templates based on the product and label under inspection.

The storage path for graphical templates is:
`GE-Label-Inspection/data/labels/<model_family>/<dcatno>/<label_num>/template/`

*   `<model_family>`, `<dcatno>`, and `<label_num>` are dynamic variables corresponding to the specific product and label being inspected.
*   Within the `template/` directory, each `.jpg` or `.png` file represents a unique graphical template. For instance, a label featuring three distinct logos would have three corresponding image files in this directory.

Similarly, the ground-truth text data, used for the OCR process, is stored in a JSON file located at:
`GE-Label-Inspection/data/labels/<model_family>/<dcatno>/ocr_master_data.json`

### 3. The Teaching Module

The system incorporates a user-facing **"Training"** module, accessible via the `/training` route in the client-side application (`MainApp.js` loads the `Training` component at `GE-Label-Inspection/Client/src/Component/Pages/Training/Training.js`).

This module provides an interface for users to:

1.  **Upload Master Images:** Users can upload a "master" image of a new, correctly labeled product.
2.  **Define Regions of Interest (ROIs):** Users interact with the uploaded master image to delineate specific regions.
3.  **Crop and Save Logos:** By drawing bounding boxes around each logo or graphical element, users can extract these regions. The application then saves these cropped sections as individual image files into the designated `template/` directory on the backend.
4.  **Enter Ground-Truth Text:** For textual content, users input the exact expected text for specific regions. This ground-truth information is then stored in the `ocr_master_data.json` configuration file.

This user-driven configuration process is how the system is "taught" to identify and verify the various components of each specific label. If a label has both logos and text, the user explicitly defines the regions for logos (for template matching) and text (for OCR) using bounding boxes within this "Training" interface.

## Technologies Used

The GE-Label-Inspection system uses a variety of technologies, including:

*   **Python:** The backend is written in Python.
*   **React:** The web application is built using the React library.
*   **Socket.IO:** Socket.IO is used for real-time communication between the mobile application, the backend, and the web application.
*   **Docker:** The backend is containerized using Docker.
*   **OpenCV:** OpenCV is used for various computer vision tasks, such as image preprocessing and template matching.
*   **PaddleOCR:** PaddleOCR is used for Optical Character Recognition (OCR).
*   **YOLO (Ultralytics):** The `ultralytics` library is used for object detection, likely to detect the label in the image.
*   **Pyzbar and Pylibdmtx:** These libraries are used for decoding barcodes and data matrices.
*   **Torch:** This is the deep learning framework, which is a dependency for `ultralytics` and `paddleocr`.