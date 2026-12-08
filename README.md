# Transformer-Based Object Detection Using RT-DETR

## Project Overview

This project explores real-time object detection using **RT-DETR (Real-Time Detection Transformer)**, a transformer-based object detection model.

The project uses a pretrained RT-DETR-L model to detect and classify objects in images. It also evaluates model performance using COCO datasets and investigates how different confidence thresholds affect detection results.

## Objectives

- Implement object detection using RT-DETR.
- Detect multiple object categories in images.
- Experiment with different confidence thresholds.
- Measure prediction time.
- Evaluate model performance using COCO8 and COCO128.
- Compare precision, recall, mAP50, and mAP50-95.

## Model and Technologies

- Model: RT-DETR-L (pretrained weights)
- Framework: Ultralytics
- Language: Python
- Environment: Google Colab
- Hardware used for evaluation: NVIDIA Tesla T4 GPU

## Experiments

### 1. Confidence Threshold Experiment

The model was tested using three confidence thresholds:

| Confidence Threshold | Objects Detected |
|---|---:|
| 0.25 | 25 |
| 0.50 | 13 |
| 0.75 | 6 |

Increasing the confidence threshold reduced the number of detected objects.

### 2. Image Prediction Experiment

The model was tested on four images containing different objects:

- Furniture
- People
- Cars
- Dogs and cats

The resulting prediction images are available in the `images` directory.

### 3. Dataset Evaluation

The pretrained model was evaluated on COCO8 and COCO128.

| Metric | COCO8 | COCO128 |
|---|---:|---:|
| Precision | 75.96% | 84.38% |
| Recall | 86.74% | 73.60% |
| mAP50 | 89.93% | 84.91% |
| mAP50-95 | 73.64% | 65.38% |

These results are from the evaluation runs documented in the notebook. COCO8 and COCO128 are small evaluation subsets, so these results should not be interpreted as full COCO benchmark performance.

## Project Structure

```text
RT-DETR-Object-Detection/
│
├── notebooks/
│   └── RT-DETR_Object_Detection.ipynb
│
├── results/
│   └── RT_DETR_Dataset_Comparison.csv
│
├── images/
│   └── Prediction images
│
├── README.md
└── requirements.txt
```

## Installation

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

## Running the Project

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required libraries.
3. Load the pretrained RT-DETR model.
4. Upload an image.
5. Run the prediction and evaluation cells.

## Important Note

This project uses pretrained RT-DETR-L weights. It focuses on inference, experimentation, and evaluation. It does not claim to train or fine-tune RT-DETR on a custom dataset.

## Future Improvements

- Evaluate the model on the full COCO validation dataset.
- Test on a larger and more diverse collection of images.
- Compare RT-DETR with other object detection models.
- Explore model fine-tuning on a custom dataset.

## Author

Waqar Ahmad

## License

This project is intended for educational and research purposes.
