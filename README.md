# EcoSort — Machine Learning-Based Waste Classification

### Machine Learning University Group Project

EcoSort is a machine learning-based waste classification application designed to support sustainable waste management through image classification and material-specific sorting guidance.

The application uses a trained MobileNetV2 deep learning model to classify waste images into six material categories. The selected model is deployed using ONNX Runtime Web, allowing image classification to be performed entirely within the user's browser.

## Live Demonstration

[![Launch EcoSort](https://img.shields.io/badge/Launch_EcoSort-228B22?style=for-the-badge&logo=github&logoColor=white)](https://scarlet-rave.github.io/EcoSort-Waste-Classification/)

**Website:** https://scarlet-rave.github.io/EcoSort-Waste-Classification/

The application does not require users to install Python, download machine learning frameworks, or access a paid inference service.

---

## Overview

Improper waste sorting can reduce recycling efficiency and contribute to environmental pollution.

Identifying the material of a waste item is an important part of determining how it should be handled. However, users may have difficulty identifying unfamiliar materials or understanding the appropriate sorting procedures.

EcoSort addresses this problem by combining image classification with material-specific sorting guidance.

Users can upload an image of a waste item, receive a predicted material category, and explore relevant sorting recommendations through an interactive web interface.

---

## Project Objectives

- Develop a machine learning-based waste image classification system.
- Compare different convolutional neural network architectures.
- Evaluate classification performance using appropriate evaluation metrics.
- Select a suitable model based on validation performance.
- Deploy the selected model in a browser-based application.
- Provide accessible waste-sorting guidance.
- Demonstrate the practical application of machine learning in sustainable waste management.

---

## Main Features

### Image Classification

- Upload waste images through the browser.
- Support JPEG and PNG image formats.
- Drag-and-drop image upload.
- Display uploaded image previews.
- Classify waste into six material categories.
- Display the highest-scoring material prediction.
- Display individual classification scores.
- Flag low-scoring predictions for manual review.

### Sorting Guidance

- Material-specific sorting recommendations.
- General recycling guidance.
- Waste preparation suggestions.
- Material-specific precautions.
- Independent sorting guide for all six categories.

### Browser-Based Inference

- Local image processing within the browser.
- ONNX Runtime Web integration.
- WebAssembly-based model execution.
- Background inference using browser workers.
- No dedicated Python inference server.
- No image uploads to an external classification API.

### User Interface

- React-based application.
- Responsive interface.
- Image selection, replacement, and removal.
- Expandable classification results.
- Classification, Sorting Guide, and About sections.
- Preservation of the current image and classification result during navigation.

---

## Waste Classification Categories

The application classifies waste images into six categories.

| Category | Description |
| --- | --- |
| Cardboard | Cardboard-based packaging and materials |
| Glass | Glass-based containers and objects |
| Metal | Metallic waste materials |
| Paper | Paper-based products |
| Plastic | Plastic-based products and packaging |
| Trash | Waste that does not clearly belong to the other categories |

The predicted material category provides general guidance only.

Actual recycling acceptance depends on local waste collection rules, material condition, contamination, and applicable disposal requirements.

---

## System Architecture

```text
Waste Image
     |
     v
React Web Interface
     |
     v
Image Validation
     |
     v
Image Decoding
     |
     v
Orientation Correction
     |
     v
RGB Conversion
     |
     v
Image Resizing (224 x 224)
     |
     v
ImageNet Normalization
     |
     v
Browser Inference Worker
     |
     v
ONNX Runtime Web
     |
     v
MobileNetV2 Classification Model
     |
     v
Six Material Classification Scores
     |
     v
Prediction and Review Threshold
     |
     +------------------------+
     |                        |
     v                        v
Predicted Material      Manual Review Flag
     |
     v
Material Sorting Guidance
     |
     v
Classification Results
```

---

## Dataset

The original machine learning research project uses the TrashNet dataset.

TrashNet contains images representing six waste material categories:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

The dataset is relatively small and contains an imbalanced distribution of material categories.

The trash category contains fewer training examples than several other categories, presenting additional classification challenges.

The original dataset and research training environment are maintained separately from this deployment repository.

---

## Machine Learning Models

The original research project investigated three convolutional neural network architectures.

### Basic CNN

A custom Convolutional Neural Network used as a baseline image classification model.

The architecture learns image features through convolutional operations and uses the extracted features to classify waste materials.

### MobileNetV2

A lightweight convolutional neural network architecture designed for efficient image classification.

MobileNetV2 uses:

- Inverted residual blocks.
- Depthwise separable convolutions.
- Transfer learning from pretrained ImageNet weights.

Its computational efficiency makes it suitable for browser-based model deployment.

### ResNet18

A convolutional neural network architecture based on residual learning.

ResNet18 uses residual connections to support the training of deeper neural networks and improve feature learning.

### Selected Model

MobileNetV2 was selected for deployment based on validation macro F1 performance.

The held-out test results were not used to select the deployed model.

Only the selected MobileNetV2 ONNX model is included in this repository.

---

## Model Training and Evaluation

The original research project involved training and comparing multiple image classification models.

The evaluation methodology considered classification performance across all six material categories.

Macro F1 was used as the model selection criterion because it provides equal consideration to each category, which is particularly useful when working with an imbalanced dataset.

The selected model was subsequently exported for browser-based inference.

The original training scripts, PyTorch checkpoints, datasets, and experimental results are maintained in the separate research project.

This repository focuses on deployment and inference verification rather than model training.

---

## Model Deployment

The selected MobileNetV2 model was exported from its original PyTorch implementation into the Open Neural Network Exchange (ONNX) format.

The deployed model uses full-precision FP32 weights.

The model deployment workflow is:

```text
Original PyTorch Model
          |
          v
Validation-Based Model Selection
          |
          v
MobileNetV2
          |
          v
FP32 ONNX Export
          |
          v
Numerical Verification
          |
          v
ONNX Runtime Web
          |
          v
WebAssembly Execution
          |
          v
Browser-Based Classification
```

This approach allows the trained model to operate inside a browser without requiring a dedicated machine learning backend.

---

## Image Preprocessing

Before classification, uploaded images undergo preprocessing to match the expected model input.

### Input Validation

The application accepts:

- JPEG images.
- PNG images.
- Maximum file size of 10 MB.
- Maximum image resolution of 20 megapixels.

### Image Processing

The preprocessing workflow includes:

1. Decode the uploaded image.
2. Correct image orientation.
3. Convert the image to RGB.
4. Discard transparency where applicable.
5. Resize the image to 224 x 224 pixels.
6. Apply ImageNet normalization.
7. Prepare the input tensor.
8. Submit the processed image to the inference worker.

The preprocessing implementation uses a resizing approach designed to maintain compatibility with the original Pillow-based preprocessing workflow.

---

## Classification and Manual Review

The model produces a classification score for each of the six supported material categories.

The category with the highest score is presented as the suggested material.

The application also implements a validation-derived manual-review threshold of approximately:

```text
47.12%
```

When the highest classification score falls below this threshold, the application flags the prediction for manual review.

The displayed model scores are uncalibrated.

A displayed score should not be interpreted as a verified probability that the prediction is correct.

The review threshold does not guarantee prediction accuracy or establish safe disposal requirements.

---

## Numerical Model Verification

The exported ONNX model was compared against the original PyTorch implementation using 25 validation images.

The verification process examined numerical agreement between:

- Original PyTorch inference.
- Native ONNX inference.
- Browser-based ONNX inference.

### Recorded Verification Results

| Verification Metric | Result |
| --- | --- |
| Validation images | 25 |
| Image-decoding variants | 21 |
| Maximum absolute native ONNX score difference | Approximately 0.00000146 |
| Maximum absolute browser score difference | Approximately 0.00000206 |
| Predicted label agreement | 25/25 |
| Manual-review decision agreement | 25/25 |
| Export precision | FP32 |

These results demonstrate close numerical agreement between the tested model implementations.

They measure deployment consistency rather than classification accuracy on unseen test data.

For detailed verification information:

- [Numerical and browser verification](docs/STAGE_5C_VERIFICATION.md)
- [Machine-readable verification results](docs/stage5c_verification.json)
- [Selected model provenance](pages-ui/public/model-manifest.json)

---

## Application Interface

### Classification

The main classification section allows users to:

- Upload a waste image.
- Preview the selected image.
- Replace or remove the image.
- Run image classification.
- View the predicted material.
- Review individual category scores.
- View material-specific sorting guidance.
- Identify predictions requiring manual review.

### Sorting Guide

Provides general sorting information for all six waste categories without requiring image classification.

Users can explore preparation suggestions, material guidance, and disposal considerations.

### About EcoSort

Provides information about:

- Project objectives.
- Application functionality.
- Machine learning limitations.
- Image handling and privacy.
- References and attribution.

---

## Software & Technologies

### Machine Learning & Deep Learning

<picture><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"></picture>
<picture><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"></picture>
<picture><img alt="Torchvision" src="https://img.shields.io/badge/Torchvision-EE4C2C?style=for-the-badge"></picture>
<picture><img alt="MobileNetV2" src="https://img.shields.io/badge/MobileNetV2-005CED?style=for-the-badge"></picture>
<picture><img alt="ONNX" src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white"></picture>

### Web Development

<picture><img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"></picture>
<picture><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"></picture>
<picture><img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"></picture>
<picture><img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"></picture>

### Deployment & Development Tools

<picture><img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"></picture>
<picture><img alt="pnpm" src="https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white"></picture>
<picture><img alt="WebAssembly" src="https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white"></picture>
<picture><img alt="Figma" src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"></picture>
<picture><img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"></picture>
<picture><img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white"></picture>

---

## Technology Summary

| Technology | Purpose |
| --- | --- |
| Python | Original machine learning research and model development |
| PyTorch | Deep learning model implementation |
| Torchvision | Image processing and pretrained model architectures |
| Pillow | Original image preprocessing |
| MobileNetV2 | Selected waste classification architecture |
| ONNX | Portable trained model representation |
| ONNX Runtime Web | Browser-based inference |
| WebAssembly | Model execution within the browser |
| React | Application interface |
| TypeScript | Frontend application logic |
| Tailwind CSS | Interface styling |
| Vite | Frontend build system |
| Browser Workers | Background inference processing |
| Figma | User interface design |
| Node.js | Development environment |
| pnpm | Dependency management |
| GitHub Actions | Automated software testing, building, and deployment |
| GitHub Pages | Static website hosting |

---

## System Input and Output

### Input

- One waste image in JPEG or PNG format.
- Maximum file size of 10 MB.
- Maximum image resolution of 20 megapixels.

### Output

- Suggested waste material category.
- Six individual model classification scores.
- Manual-review status where applicable.
- Material-specific sorting guidance.
- Relevant preparation suggestions and cautions.

The application does not determine whether an item is guaranteed to be recyclable or safe to dispose of.

---

## Repository Structure

```text
EcoSort-Waste-Classification/
|
|-- .github/
|   |-- workflows/
|       |-- pages.yml
|
|-- pages-ui/
|   |-- src/
|   |-- public/
|   |   |-- ecosort-mobilenetv2.onnx
|   |   |-- model-manifest.json
|   |
|   |-- tests/
|   |-- scripts/
|   |-- package.json
|   |-- README.md
|   |-- THIRD_PARTY_NOTICES.md
|
|-- docs/
|   |-- GITHUB_PAGES.md
|   |-- STAGE_5C_VERIFICATION.md
|   |-- stage5c_verification.json
|
|-- SOURCE_INVENTORY.json
|-- README.md
```

### `pages-ui/src/`

Contains the main application interface and browser-based classification implementation.

### `pages-ui/public/`

Contains deployment assets, including the selected ONNX model, model manifest, and sorting catalog.

### `pages-ui/tests/`

Contains automated software tests and test fixtures.

### `pages-ui/scripts/`

Contains development, verification, and build-related scripts.

### `docs/`

Contains technical documentation, deployment instructions, and model verification reports.

### `.github/workflows/`

Contains the GitHub Actions workflow responsible for testing, building, and deploying the application.

### `SOURCE_INVENTORY.json`

Contains source file hashes recorded when the clean deployment repository was prepared.

---

## Installation and Local Development

### Prerequisites

The documented maintainer environment uses:

- Node.js 24.19.0
- pnpm 11.25.0
- Git
- A modern web browser

### Clone the Repository

```powershell
git clone https://github.com/Scarlet-Rave/EcoSort-Waste-Classification.git
```

### Navigate to the Repository

```powershell
cd EcoSort-Waste-Classification
```

### Install Dependencies

```powershell
pnpm.cmd --dir pages-ui install --frozen-lockfile
```

### Run Software Tests

```powershell
pnpm.cmd --dir pages-ui test
```

### Build the Application

```powershell
pnpm.cmd --dir pages-ui build
```

### Preview the Production Build

```powershell
pnpm.cmd --dir pages-ui preview
```

Visitors using the published website do not need to install these development tools.

---

## GitHub Pages Deployment

EcoSort is deployed as a static web application through GitHub Pages.

The GitHub Actions workflow manages:

- Dependency installation.
- Automated software tests.
- Application building.
- Deployment artifact preparation.
- GitHub Pages publication.

The workflow supplies the appropriate GitHub Pages base path automatically.

No dedicated Python server or externally hosted inference API is required.

Additional deployment information is available in:

[GitHub Pages Deployment Guide](docs/GITHUB_PAGES.md)

---

## Privacy and Security

Image classification is performed within the visitor's browser.

Uploaded images are processed locally and are not transmitted to a remote classification service.

The application also implements:

- Image file-type validation.
- File-size restrictions.
- Image-dimension restrictions.
- Model file-size verification.
- SHA-256 model fingerprint verification.

The website still makes normal hosting and asset requests, including external font requests when available.

Model fingerprint verification checks consistency with the supplied manifest. It does not replace trust in the hosting environment or constitute a complete security audit.

---

## Technical Skills Demonstrated

This project demonstrates practical experience in:

- Machine learning.
- Deep learning.
- Convolutional neural networks.
- Image classification.
- Transfer learning.
- Model selection and evaluation.
- Macro F1 evaluation.
- Image preprocessing.
- Model export and deployment.
- ONNX integration.
- Numerical model verification.
- Browser-based inference.
- WebAssembly integration.
- Background processing using browser workers.
- React and TypeScript development.
- Input validation.
- Automated software testing.
- User interface design.
- GitHub Actions.
- Static website deployment.

---

## Current Limitations

### Dataset Limitations

TrashNet is relatively small and contains an imbalanced distribution of waste categories.

The limited number of examples may reduce the model's ability to generalize to unfamiliar waste items.

### Classification Limitations

The model predicts one category for a single still image.

Classification performance may be affected by:

- Poor lighting.
- Blurred images.
- Multiple objects.
- Mixed materials.
- Contaminated waste.
- Unfamiliar objects.
- Complex backgrounds.

### Score Interpretation

Model scores are uncalibrated.

A high classification score does not guarantee that the prediction is correct.

### Recycling and Disposal Guidance

The application provides general material-specific guidance.

Actual recycling acceptance and safe disposal depend on local requirements and the condition of the item.

### Browser Performance

The initial model and runtime download is approximately 24 MB.

Inference speed and memory requirements may vary depending on the user's device and browser.

### Browser Compatibility

The documented browser verification includes Windows Chrome and mobile emulation.

Physical mobile devices and other browser engines have not been comprehensively verified in the supplied verification report.

### Research Reproducibility

The complete training dataset, original PyTorch checkpoints, training scripts, and research experiments are maintained separately.

This repository does not independently reproduce the complete model training and formal evaluation workflow.

---

## Future Improvements

- Expand the training dataset.
- Improve class balance.
- Investigate additional deep learning architectures.
- Improve model generalization.
- Introduce classification score calibration.
- Improve recognition of mixed-material waste.
- Investigate object detection for multiple waste items.
- Evaluate model quantization.
- Reduce initial model download size.
- Improve inference performance on lower-powered devices.
- Expand physical-device and cross-browser testing.
- Introduce region-specific sorting guidance.
- Improve interface accessibility.

---

## Technical Documentation

Additional project documentation is available below:

- [Browser application and inference contract](pages-ui/README.md)
- [GitHub Pages deployment guide](docs/GITHUB_PAGES.md)
- [Numerical and browser verification](docs/STAGE_5C_VERIFICATION.md)
- [Machine-readable verification results](docs/stage5c_verification.json)
- [Third-party attribution and licenses](pages-ui/THIRD_PARTY_NOTICES.md)
- [Selected model provenance](pages-ui/public/model-manifest.json)

---

## Project Scope

EcoSort combines machine learning research, model deployment, frontend application development, and sustainability-oriented software design.

The original research project investigated and compared multiple image classification architectures.

This repository represents the browser-based deployment of the selected MobileNetV2 model.

Only the selected exported ONNX model is included. Model training and formal held-out test evaluation are not executed within the GitHub Actions workflow.

---

## Attribution and Licensing

EcoSort incorporates third-party software, pretrained model technology, research resources, and dataset-related materials.

See the following document for available attribution and licensing information:

[Third-Party Notices](pages-ui/THIRD_PARTY_NOTICES.md)

The repository's own source code, design assets, trained model weights, and dataset redistribution rights remain subject to their applicable ownership and licensing conditions.

---

## Disclaimer

EcoSort is an educational machine learning and sustainable waste management project.

Model predictions and sorting recommendations are intended for general informational purposes.

The application does not guarantee classification accuracy, recyclability, or safe disposal.

Users should independently verify local waste collection requirements and follow appropriate disposal guidelines.
