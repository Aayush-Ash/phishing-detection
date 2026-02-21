# Multi-Channel Phishing Detection Project

This project implements a multi-channel URL and Web detection model. This system tackles the identified research gaps in web security by fusing LLM/Transformer-based text features, CNN-based character features, and sequential (LSTM) JavaScript traces into a single model to detect phishing, malware, and benign sites.

## Project Structure

1.  **`models/models.py`**: Contains the PyTorch neural network architectures:
    *   `URLTransformerChannel`: Leverages `distilbert-base-uncased` to analyze URL tokens.
    *   `CharCNNChannel`: Extracts hierarchical, character-level features from URLs to handle obfuscation.
    *   `JSTraceLSTMChannel`: Uses a bidirectional LSTM to process execution traces of JavaScript code.
    *   `MultiChannelFusionNetwork`: Fuses outputs from all channels and classifies the site.
2.  **`data/dataset.py`**: The PyTorch `Dataset` class (`PhishingMultiModalDataset`) that loads multi-modal data and dynamically applies *adversarial augmentations* (e.g., URL percent-encoding injection) to improve model robustness.
3.  **`train.py`**: The main script containing the PyTorch training and validation loop, utilizing Cross-Entropy loss for multi-class categorization. 
4.  **`predict.py`**: A standalone inference tool class `PhishingDetector` capable of evaluating real-world URLs and JS snippets seamlessly.

## Getting Started

### Local Installation

To begin training the model with your actual dataset (or testing inference), you will need to install the project dependencies.

```bash
pip install -r requirements.txt
```

> **Note:** The system defaults to running on the CPU (`cpu`) if `cuda` is unavailable, but it is highly recommended to have a PyTorch CUDA installation given the size of the HuggingFace Transformers models.

After installing dependencies, you can start the training sanity check:

```bash
python train.py
```

Once the model weights are generated (`models/multi_channel_phishing.pth`), you can test the prediction engine:

```bash
python predict.py
```

### Docker Setup

To run the application inside a Docker container:

1. Build the Docker image:
```bash
docker build -t phishing-detector .
```

2. Run the container:
```bash
docker run -it phishing-detector
```

By default, the container will run the `predict.py` script.

## Next Steps
The core foundation is fully functional. Moving forward, consider gathering a massive, multi-modal dataset (e.g., URLs alongside crawled JS traces and image frames) and swapping the pandas DataFrame loader in `dataset.py` with your custom data source!
