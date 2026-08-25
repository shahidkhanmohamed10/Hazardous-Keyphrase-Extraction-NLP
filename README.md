# Hazardous Keyphrase Extraction using NLP

## About the Project

This project is based on **Natural Language Processing (NLP)** and focuses on extracting important hazardous or critical-risk information from industrial accident reports.

The project uses accident descriptions as text input and tries to identify the important words or phrases related to the **critical risk** involved in an accident.

The work was developed using **Google Colab** and Python.

## Dataset

The dataset used in this project is the **Industrial Safety and Health Analytics Database** from Kaggle.

The dataset contains information about industrial accidents, including:

* Accident date
* Country
* Location
* Industry sector
* Accident level
* Potential accident level
* Employee status
* Critical risk
* Accident description

The dataset contains 425 records, of which 411 records were used after preprocessing.

The main columns used in this project are:

* `Description` – contains the accident description.
* `Critical Risk` – contains the critical risk associated with the accident.

## Approach

The main steps followed in the project are:

1. Load the industrial accident dataset.
2. Clean and preprocess the accident descriptions.
3. Analyze the text using NLP techniques.
4. Prepare the data for model processing.
5. Use transformer-based NLP models for text representation.
6. Use **DistilBERT** as part of the NLP workflow.
7. Extract important keyphrases related to accident risks.
8. Analyze the extracted information.

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-learn
* spaCy
* Hugging Face Transformers
* Hugging Face Datasets
* DistilBERT
* Sentence Transformers
* Seqeval
* Matplotlib
* Seaborn
* Gradio
* KaggleHub

## Project Structure

```text
Hazardous-Keyphrase-Extraction-NLP/
│
├── hazardouskeyphrase1.ipynb
└── README.md
```

## How to Run

### Using Google Colab

The project was developed in Google Colab.

1. Open `hazardouskeyphrase1.ipynb`.
2. Open the notebook in Google Colab.
3. Run the cells in order.
4. Install the required libraries when prompted.
5. The dataset is downloaded using KaggleHub.
6. Run the NLP and keyphrase extraction steps.

### Running Locally

Clone the repository:

```bash
git clone https://github.com/shahidkhanmohamed10/Hazardous-Keyphrase-Extraction-NLP.git
```

Go to the project folder:

```bash
cd Hazardous-Keyphrase-Extraction-NLP
```

Install the required packages:

```bash
pip install pandas numpy scikit-learn spacy transformers datasets evaluate seqeval sentence-transformers matplotlib seaborn gradio kagglehub accelerate pdfplumber
```

Install the spaCy English model:

```bash
python -m spacy download en_core_web_sm
```

Then open the notebook:

```bash
jupyter notebook hazardouskeyphrase1.ipynb
```

## Project Goal

The main goal of this project is to use NLP to make it easier to identify important safety-related information from industrial accident descriptions.

This can help in understanding the types of risks mentioned in accident reports and can be useful for further research in industrial safety and NLP.

## Future Work

Some possible improvements for the project are:

* Train and fine-tune a model specifically for hazardous keyphrase extraction.
* Use a larger accident-report dataset.
* Improve the keyphrase extraction method.
* Compare different transformer models.
* Add better evaluation metrics.
* Create a simple web interface for users to enter an accident description and get the extracted risks.

## Author

**Shahid Khan Mohammed**

GitHub:
https://github.com/shahidkhanmohamed10

## Repository

https://github.com/shahidkhanmohamed10/Hazardous-Keyphrase-Extraction-NLP
