
# Cyberbullying Detection App

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-DistilBERT-yellow)
![Accuracy](https://img.shields.io/badge/Accuracy-86.27%25-brightgreen)
![Research](https://img.shields.io/badge/Research-TUBITAK%202209--A-red)

## Project Overview

An artificial intelligence-based cyberbullying detection research project focused on improving digital safety, particularly for women exposed to online harassment and cyber violence.

The project uses Natural Language Processing (NLP) and a fine-tuned DistilBERT model to identify and classify cyberbullying in textual content.

Developed within the scope of the TÜBİTAK 2209-A undergraduate research project.

## Objectives

- Detect cyberbullying in digital text.
- Identify different categories of online harassment.
- Support digital safety and cybersecurity awareness.
- Evaluate the effectiveness of transformer-based language models.
- Establish a foundation for a mobile cyberbullying detection application.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- DistilBERT
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Dataset

The dataset contains 47,692 labeled tweets across six categories.

| Category | Samples |
|---|---:|
| Age | 7,992 |
| Ethnicity | 7,961 |
| Gender | 7,973 |
| Not Cyberbullying | 7,945 |
| Other Cyberbullying | 7,823 |
| Religion | 7,998 |
| Total | 47,692 |

### Dataset Split

| Split | Samples | Ratio |
|---|---:|---:|
| Training | 38,153 | 80% |
| Validation | 4,769 | 10% |
| Testing | 4,770 | 10% |

## Methodology

1. Dataset loading and exploratory data analysis
2. Label encoding
3. Stratified dataset splitting
4. Text tokenization
5. DistilBERT fine-tuning
6. Model training and validation
7. Performance evaluation
8. Visualization of classification results

### Model Architecture

The project uses `distilbert-base-uncased`, a lightweight transformer-based language model.

- Task: Multi-class text classification
- Number of classes: 6
- Maximum token length: 128
- Framework: PyTorch
- Random seed for dataset splitting: 42

## Model Performance

| Metric | Score |
|---|---:|
| Test Accuracy | 86.27% |
| Weighted Precision | 0.8610 |
| Weighted Recall | 0.8627 |
| Weighted F1-Score | 0.8598 |
| Macro F1-Score | 0.8591 |

### Classification Results

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Age | 0.9825 | 0.9825 | 0.9825 |
| Ethnicity | 0.9860 | 0.9749 | 0.9804 |
| Gender | 0.8583 | 0.9261 | 0.8909 |
| Not Cyberbullying | 0.7202 | 0.5698 | 0.6362 |
| Other Cyberbullying | 0.6705 | 0.7442 | 0.7055 |
| Religion | 0.9443 | 0.9750 | 0.9594 |

## Visual Results

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

### Training Curves

![Training Curves](training_curves.png)

## Repository Structure

- `siberzorbalıktubitak.ipynb` — Model training and evaluation
- `classification_report.txt` — Detailed classification metrics
- `confusion_matrix.png` — Confusion matrix visualization
- `training_curves.png` — Training performance visualization
- `README.md` — Project documentation
- `.gitignore` — Git exclusion rules

## Getting Started

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Enable GPU acceleration.
4. Install the required dependencies using the first notebook cell.
5. Obtain the cyberbullying dataset and upload the `cyberbullying_tweets.csv.zip` file to the Colab environment.
6. Verify the dataset paths.
7. Execute the notebook cells sequentially.

[Open in Google Colab](https://colab.research.google.com/github/melikealts/Cyberbullying-Detection-App/blob/main/siberzorbal%C4%B1ktubitak.ipynb)

## Research Significance

This research combines artificial intelligence, natural language processing and cybersecurity to address online harassment.

The project aims to contribute to safer digital environments through automated text classification and the identification of potentially harmful content.

## Limitations

- The current model is trained on English-language tweets.
- Classification performance varies across categories.
- Context, sarcasm and ambiguous language may cause incorrect predictions.
- The model should support human judgment rather than replace it.

## Future Development

- Mobile application integration
- Turkish and multilingual language support
- Automatic translation
- Real-time message analysis
- Email content analysis
- Threat detection and risk assessment
- User-friendly analytical dashboard
- Privacy-preserving text processing

## Academic Context

- University: Fırat University
- Department: Digital Forensics Engineering
- Research Program: TÜBİTAK 2209-A

## Developer

**Melike Altaş**

Digital Forensics Engineering Student

Research Interests:

- Artificial Intelligence
- Cybersecurity
- Digital Forensics
- Natural Language Processing
- Deep Learning

GitHub: [melikealts](https://github.com/melikealts)

---

This project is intended for academic and research purposes.

