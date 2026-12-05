# Netflix Content Interest Analysis

Final project for IS 4487-015.

## Team

- Rane Covington
- Abigail Younger
- Megan Smith
- Jaika Van Vlasselaer

## Project

This project analyzes Netflix catalog characteristics and public IMDb title data to estimate public interest in movies and TV series. The final notebook compares Linear Regression, KNN Regression, and Random Forest, and discusses the models' business implications for Netflix.

## Files

- `Netflix_Content_Interest_Analysis (1).ipynb` - complete analysis notebook
- `data/netflix_titles.csv.csv` - Netflix catalog data
- `requirements.txt` - Python dependencies

## Run

```bash
python -m pip install -r requirements.txt
jupyter notebook "Netflix_Content_Interest_Analysis (1).ipynb"
```

The notebook downloads the two IMDb datasets directly from IMDb and reads the Netflix catalog from the `data` directory.

## Presentation

Presentation video: https://youtu.be/sHxMRcUxsDs
