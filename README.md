\# Railway Rust Detection: A Comparative Study



A comparative evaluation of Traditional Computer Vision, Zero-Shot Vision-Language Models (VLMs), and Fine-Tuned Convolutional Neural Networks (CNNs) for railway rust detection.



\## Research Overview



The study evaluates nine models across three methodological approaches using a shared, balanced Golden Test Set of 150 railway images.



\### 1. Traditional Computer Vision

\- Color Features + Random Forest

\- GLCM/LBP + SVM

\- HOG + SVM



\### 2. Vision-Language Models

\- Qwen2.5-VL-3B

\- LLaVA-1.5-7B

\- PaliGemma-3B



\### 3. Convolutional Neural Networks

\- ResNet50

\- MobileNetV2

\- EfficientNetB0



\## Key Findings



\- Color Features + Random Forest achieved the highest reliable F1-score of \*\*95.95%\*\*.

\- ResNet50 achieved the best CNN F1-score of \*\*92.31%\*\*.

\- Zero-shot VLMs demonstrated lower and less consistent performance in this evaluation.



\## Evaluation Metrics



Accuracy, Precision, Recall, F1-score, Confusion Matrices, and Inference Latency.



\## Repository Structure



\- `dataset/` – Golden Test Set

\- `notebooks/` – Model implementation notebooks

\- `results/` – Evaluation metrics and visualizations

\- `docs/` – Research documentation



\## Technologies



Python, Google Colab, OpenCV, Scikit-learn, TensorFlow, and Hugging Face Transformers.



\## Author



\*\*Abhijit Paul\*\*



GitHub: \[ABHIJITPAUL-2004](https://github.com/ABHIJITPAUL-2004)

