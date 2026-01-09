# Image Detection Model

This repository contains an image recognition tool built with PyTorch and torchvision. It utilizes a pre-trained **ResNet101** model to classify input images into one of the 1,000 ImageNet object categories.

## 🚀 Features
- **Deep Learning Architecture**: Uses the powerful ResNet101 neural network.
- **Pre-trained Weights**: Leverages transfer learning with weights pre-trained on the ImageNet dataset.
- **Easy Integration**: Designed to run in Google Colab with widget support for easy image uploading.
- **Real-time Inference**: processing, normalization, and prediction in a streamlined pipeline.

## 🛠️ Dependencies
This project requires Python and the following libraries:
- `torch`
- `torchvision`
- `Pillow` (PIL)
- `google.colab` (if running in the Colab environment)

## 📂 Project Structure
- `imageRecognitionModel.ipynb`: The main Jupyter Notebook containing the model loading, preprocessing, and inference logic.
- `imagenet_classes.txt`: (Required) A text file containing the list of 1000 ImageNet labels, used to map the model's output index to a human-readable name.

## ⚙️ How It Works
1. **Model Loading**: The script initializes a `resnet101` model with pre-trained weights.
2. **Preprocessing**: Input images are automatically resized to 256x256, center-cropped to 224x224, converted to tensors, and normalized to match ImageNet statistics.
3. **Inference**: The model processes the image and outputs a probability vector.
4. **Decoding**: The output with the highest probability is matched against `imagenet_classes.txt` to identify the object (e.g., "Border Collie").

## 💻 Usage

### Running on Google Colab
1. Open the `imageRecognitionModel.ipynb` file in Google Colab.
2. Ensure you have the `imagenet_classes.txt` file available in your environment (you may need to upload it).
3. Run the cell.
4. When prompted by the upload widget, select an image (JPG/PNG) from your local machine.
5. The model will display the predicted class and the confidence percentage.

### Example Output
```text
Saving dog.jpg to dog.jpg
('232, Border_collie', 37.838356018066406)
