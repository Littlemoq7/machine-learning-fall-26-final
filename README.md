# Machine Learning Fall 2026 Project

By Connor Moquin, Weiya Wang, and Walter Waverley   

This project uses the Name-That-LLM Kaggle competition dataset to train a model to distinguish between the text output of 18 different frontier LLMs.

The final code containing our full process and results is in main.ipynb. To run the code locally, first create a Kaggle account, join the competition, and set up an API token to access the data. Then create a virtual environment and install the dependencies listed in the requirements.txt file:

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Then run all cells in main.ipynb.

The notebook we submitted to the Kaggle competition is in the kaggle_submission folder. separate_draft_code contains drafts of code that was later merged into main.ipynb.

Connor created main_baseline.ipynb, kaggle_test.ipynb, and edited and reviewed all code before combining it into main.ipynb. Weiya created ModernBERT_LoRA_Tfidf_mix.ipynb and contributed the company level analysis to main. Walter created Qwen3_Embedding.ipynb and assisted Connor in integrating it into the main notebook.