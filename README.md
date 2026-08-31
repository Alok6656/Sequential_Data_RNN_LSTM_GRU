# Sequential Data Analysis — RNN, LSTM, GRU

This project implements Assignment 2 from the supplied assignment document.

## Dataset
Women's E-Commerce Clothing Reviews from Kaggle.

Download the CSV and place it in:
`data/`

## Run
1. Create a virtual environment.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Start Jupyter:
   `jupyter notebook`
4. Open `Sequential_Data_RNN_LSTM_GRU.ipynb`.
5. Run the cells from top to bottom.

## Sentiment labels
- Rating 1–2 -> Negative (0)
- Rating 4–5 -> Positive (1)
- Rating 3 -> removed as neutral

## Models
- Vanilla RNN
- LSTM
- GRU

The notebook reports test accuracy, validation accuracy, training time, classification reports and convergence plots.
