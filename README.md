# Pass-or-fail predictor

A small web app that estimates the chance that a student passes an exam (final score 40 or more) from
five study habits. It is a practice project built on made-up data.

A teacher or student could use an app like this to see who might benefit from extra help early. This version is for practice only.

## About the model

- Model: logistic regression (scikit-learn), trained on 400 made-up students.
- Inputs: study hours per week, attendance, sleep hours, practice tests taken, previous score.
- Output: the chance of passing, and "likely to pass" or "at risk of failing".
- Test results (80 students the model never saw): accuracy 0.900, recall for fail 0.667 (it found 12 of the 18 who failed).

Full details, weaknesses and fairness concerns: see [model-report.pdf](model-report.pdf).

## Start the app on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# Windows cmd.exe:     .venv\Scripts\activate.bat
# macOS or Linux:      source .venv/bin/activate
pip install -r requirements.txt
python train_model.py        # saves model.joblib and model_info.json
streamlit run app.py         # opens the app in your browser
```

Gradio version: `pip install gradio`, then `python app_gradio.py` and open the address it prints.

## Files

| File | What it is |
|---|---|
| app.py | the Streamlit app |
| app_gradio.py | the same app with Gradio |
| train_model.py | trains, tests and saves the model |
| requirements.txt | the Python packages the app needs |
| ml_student_scores_v1.csv | the made-up training data |
| model-report.pdf | the one-page model report |

## Limits

Do not use it to make decisions about real students. It learned from made-up data, misses 6 of 18 failing test students, and knows nothing about health, family or exam day. Across 5-fold cross-validation it found only 53% of failing students on average.
