
# System Architecture

## 1. Overview

The project uses a machine learning pipeline to classify URLs as potentially legitimate or phishing.

## 2. Proposed Workflow

1. User provides a URL.
2. URL preprocessing is performed.
3. Relevant URL features are extracted.
4. Extracted features are passed to a trained ML model.
5. The model produces a classification.
6. The application displays the result.

## 3. Architecture Components

| Component | Responsibility |
|---|---|
| User Interface | Accepts URL input |
| Feature Extractor | Extracts URL characteristics |
| ML Model | Classifies the URL |
| Prediction Module | Processes model output |
| Results Interface | Displays classification |

## 4. Current Status
