# NewsBot Intelligence System 2.0

## Individual GitHub Submission

**Student:** Tobias Chow  
**Course:** ITAI 2373 – Natural Language Processing  
**Group:** NLP Builders

This repository is my individual GitHub submission for the NewsBot Intelligence System 2.0 group final project.

The project was collaboratively developed by four team members, building upon the original midterm NewsBot system. This repository was forked from the group final project repository to satisfy the individual GitHub submission requirement.

**Original Group Repository:**  
https://github.com/malekoman14-ship-it/Final-Project 

**My Individual Repository:**  
https://github.com/TobiasC05/ITAI-2373-NewsBot-Final-Project

## Project Overview

NewsBot Intelligence System 2.0 integrates advanced NLP techniques across four core system modules:

- **Module A:** Advanced Content Analysis Engine
- **Module B:** Language Understanding and Generation
- **Module C:** Multilingual Intelligence
- **Module D:** Conversational Interface

## My Contributions

My individual contributions to the original NewsBot system focused on:

- **Module 3:** TF-IDF Feature Extraction and Analysis
- **Module 4:** Part-of-Speech (POS) Pattern Analysis

These foundational components support the enhanced NLP capabilities of NewsBot Intelligence System 2.0.

## Team Members

- Oman Malek
- Tobias Chow
- Mahdi Mohammadkhani
- Cristal Williams

## Team Collaboration

The final project integrates concepts from all 12 NLP course modules and represents the combined work of the group. All original team contributions and collaborative work are preserved and acknowledged.

ITAI 2373 final project · Oman Malek, Tobias Chow, Cris Williams, and Mahdi Mohammadkhani · NewsBotTeam

NewsBot classifies articles, discovers topics, compares bilingual coverage, and answers follow-up questions against a collection with source links.

## Run in Google Colab

1. Open `notebooks/07_System_Integration.ipynb` in Google Colab (File → Upload notebook).
2. Obtain the approved labeled `BBC News Train.csv` from the [BBC News Classification competition](https://www.kaggle.com/competitions/learn-ai-bbc/data). Use only data you have permission to access and redistribute.
3. The notebook includes a dated bilingual demo. To use your own coverage, copy `data/raw/coverage_template.csv` to `coverage.csv`, add source-attributed texts and assign the same event ID to related articles.
4. Run all cells and upload the labeled BBC training CSV in the dataset prompt. The notebook is self-contained and writes a local copy of its bundled modules. Internet access is needed for dependency and model downloads.
5. Keep the generated metrics and capture the charts and demo screenshots for your reports.

## Architecture

`src/data_processing.py` validates inputs. `src/analysis.py` contains classification, topics, sentiment and NER. `src/multilingual.py` detects language, translates Spanish and aggregates coverage. `src/language_models.py` embeds articles and sentences. `src/conversation.py` handles follow-ups and export. `src/system.py` connects the components.

Local installation targets Python 3.12. Install `requirements.txt`, then run `python -m spacy download en_core_web_sm` and `python -m nltk.downloader vader_lexicon`. Run the offline checks from the project folder with `python -m unittest discover -s tests -v`.

See [user guide](docs/user_guide.md), [API reference](docs/api_reference.md), [deployment guide](docs/deployment_guide.md), and [individual contributions](docs/individual_contributions.md).

## Credits

Based on ITAI 2373's supplied midterm and final guidance. Uses scikit-learn, spaCy, VADER, langdetect, Marian OPUS-MT (Helsinki-NLP/opus-mt-es-en), Sentence Transformers (all-MiniLM-L6-v2), pandas and Plotly. ChatGPT drafted final-project code, tests and submission materials. Record team-authored implementation, testing, and editorial work in the contributions log before submission.

## Bilingual demonstration data

The included coverage.csv contains four source-linked paraphrases of NASA and RTVE reporting, paired by the Artemis II launch and return. It demonstrates the workflow on two dates and two publishers. It is a small curated example. Publisher and language are confounded, so comparisons are descriptive and cannot establish cultural differences.

## Optional bonus work

- **Web frontend:** `app.py` runs the Artemis II workflow in Streamlit. See the [web app guide](docs/bonus_web_app.md) for setup and the demo sequence.
- **Advanced research:** The [few-shot study](reports/few_shot_study.md) measures how many labeled BBC examples per category the classifier needs. Section E of the bonus notebook reproduces it.
