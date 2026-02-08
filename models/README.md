# Loan Approval Project - Two Stage ML Application

## Overview:
TWO STAGE MODEL:
1. Classify the applicant as Approved/Rejected for loan
2. IF APPROVED---> then predict the loan amount

## Quickstack(local)
1. Create venv:
- uv venv
- uv pip install -r requirements.txt

2. Put your trained 'stage_1....pkl' and 'stage_2...pkl' files in 'models\'.
3. Run locally:
- CLI : 'uv run python main.py'
- Interface/UI : 'uv run streamlit run streamlit_app.py'

## Config
See 'config.yaml' for runtime parameters(models paths)

## To Install?Freeze Additional Libraries using UV:
```bash
uv pip install -r requirements.txt
uv pip freeze > requiremnts.txt
```
## Git Instructions
```bash
git init
git add . 
git commit -m "message"
git remote add origin https://url_of_your_git_repo.git
git pull origin main --allow-unrelated-histories
git push -u origin main
```
## Note:
- Make sure the version used to create the model is same as your local environment where you are testing the main.py or streamlit app
- We are using python 3.12 for virtual environment.


