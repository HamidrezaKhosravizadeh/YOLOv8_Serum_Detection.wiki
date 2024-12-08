### Welcome to the **YOLOv8 Serum Detection** Wiki! 🧪

This wiki is designed to provide detailed information, instructions, and guidance on using the **YOLOv8 Serum Detection** project. Whether you're a beginner or an advanced developer, this guide will help you understand and utilize the repository effectively.

---

## Table of Contents

1. [[Project Overview](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#project-overview)](#project-overview)  
2. [[Installation](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#installation)](#installation)  
3. [[Dataset Preparation](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#dataset-preparation)](#dataset-preparation)  
4. [[Training the Model](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#training-the-model)](#training-the-model)  
5. [[Running the Detection Script](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#running-the-detection-script)](#running-the-detection-script)  
6. [[Using the Model in Real-Time](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#using-the-model-in-real-time)](#using-the-model-in-real-time)  
7. [[Contributing](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#contributing)](#contributing)  
8. [[License](https://chatgpt.com/c/675554c2-9264-800e-98e7-805b955a7e09#license)](#license)

---

## Project Overview

The **YOLOv8 Serum Detection** project uses the **YOLOv8 model** to detect and count serum bottles in images or video streams. It is highly adaptable and supports real-time detection using a **webcam** or an **ESP32** device. 

Key Features:
- Built using Python and YOLOv8 by **Ultralytics**.
- Real-time object detection capabilities.
- Easily integrates with webcams and IoT devices like ESP32.

---

## Installation

### Prerequisites:
- Python 3.8 or higher
- Pip (Python package manager)

### Steps:
1. Clone the repository:
   ```bash
   git clone https://github.com/HamidrezaKhosravizadeh/YOLOv8_Serum_Detection.git
   cd YOLO
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Verify the installation:
   ```bash
   python --version
   pip list
   ```

---

## Dataset Preparation

This project uses **[Roboflow](https://roboflow.com/)** for dataset preparation and annotation. Follow these steps to prepare your dataset:

1. Upload your images to [Roboflow](https://roboflow.com/).
2. Annotate the serum bottles in each image.
3. Export the dataset in YOLOv8 format.
4. Place the dataset in the appropriate directory (e.g., `datasets/serum`).

---

## Training the Model

You can train the YOLOv8 model using the dataset prepared in the previous step. Here’s how:

1. Open the training script (e.g., `train.py`).
2. Adjust the dataset paths and parameters as needed.
3. Run the script:
   ```bash
   python train.py
   ```

The trained model will be saved in the `runs` directory.

---

## Running the Detection Script

To detect serum bottles in an image, use the detection script (`detect.py`):

```bash
python detect.py --image_path your_image.jpg
```

### For video or webcam:
```bash
python detect.py --video_path your_video.mp4
```

---

## Using the Model in Real-Time

The project supports real-time detection with both webcams and ESP32 devices. For webcam detection, use the command:

```bash
python detect.py --source webcam
```

To integrate with an ESP32:
1. Upload your trained model to the ESP32 device.
2. Use the provided IoT scripts to stream real-time detection.

---

## Contributing

Contributions are welcome! Here's how you can help:
- Improve the codebase or fix bugs.
- Add new features or enhance documentation.
- Submit issues or feature requests.

Fork the repository, make changes, and create a pull request.

---

## License

This project is licensed under the MIT License. See the [[LICENSE](https://github.com/HamidrezaKhosravizadeh)](../LICENSE) file for more details.

---
