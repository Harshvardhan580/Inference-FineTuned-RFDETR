# Inference with Fine-Tuned RFDETR

This repository contains a Jupyter notebook demonstrating inference capabilities using a fine-tuned RFDETR (Real-time DEtection TRansformer) model for object detection tasks.

## 🚀 Overview

The notebook provides implementations for:
- **Image Inference**: Object detection on single images
- **Video Inference**: Frame-by-frame object detection on video files with annotated output


## 📋 Requirements

The following dependencies are required to run this notebook:

```bash
pip install rfdetr==1.2.1 supervision==0.26.1 roboflow
```

Additional standard libraries used:
- `cv2` (OpenCV)
- `PIL` (Python Imaging Library)
- `numpy`
- `pathlib`

## 🛠️ Setup

1. **Clone this repository:**
   ```bash
   git clone https://github.com/Harshvardhan580/Inference-FineTuned-RFDETR.git
   cd Inference-FineTuned-RFDETR
   ```

2. **Install required packages:**
   ```bash
   pip install -q rfdetr==1.2.1 supervision==0.26.1 roboflow
   ```

3. **Prepare your model checkpoint:**
   - Ensure you have your fine-tuned RFDETR model checkpoint (`checkpoint_best_ema.pth`)
   - Update the `checkpoint_path` variable in the notebook to point to your model file

## 📝 Usage

### Image Inference

The notebook includes functionality to perform object detection on single images:

```python
from PIL import Image
import supervision as sv
import numpy as np

# Define your class names
class_names = ["person"]  # Replace with your custom classes

# Load and process image
image = Image.open("path/to/your/image.jpg")
detections = model.predict(image, threshold=0.3)

# Visualize results with bounding boxes and labels
```

### Video Inference

For video processing, the notebook processes videos frame-by-frame:

```python
# Configuration
VIDEO_IN = "/path/to/input/video.mp4"
VIDEO_OUT = "/path/to/output/annotated_video.mp4"
THRESHOLD = 0.4

# The notebook handles:
# - Frame extraction from input video
# - Running inference on each frame
# - Annotating frames with bounding boxes and labels
# - Saving annotated video
```

## 🎯 Features

- **Real-time Processing**: Optimized for efficient inference
- **Flexible Thresholding**: Adjustable confidence thresholds
- **Visual Annotations**: Automatic bounding box and label annotations
- **Multiple Formats**: Support for both image and video inputs
- **Supervision Integration**: Uses the Supervision library for enhanced visualization

## 🔧 Configuration

### Key Parameters

- **`THRESHOLD`**: Confidence threshold for detections (default: 0.4)
- **`class_names`**: List of class names in the same order as training
- **`checkpoint_path`**: Path to your fine-tuned model checkpoint

### Customization

1. **Update Class Names**: Modify the `class_names` list to match your trained model's classes
2. **Adjust Threshold**: Change the confidence threshold based on your requirements
3. **Input/Output Paths**: Update video input and output paths as needed


## 🤝 Contributing

Feel free to contribute to this project by:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [RFDETR](https://github.com/lyuwenyu/RT-DETR) - Real-time DEtection TRansformer
- [Supervision](https://github.com/roboflow/supervision) - Computer vision utilities
- [Roboflow](https://roboflow.com/) - Computer vision infrastructure

## 📞 Contact

If you have any questions or suggestions, feel free to:
- Open an issue in this repository
- Contact the repository owner

---

**Note**: Make sure to have your fine-tuned RFDETR model checkpoint ready before running the inference notebook. The model should be trained on your specific dataset and classes should be updated accordingly in the notebook.