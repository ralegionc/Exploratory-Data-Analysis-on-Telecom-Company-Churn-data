# Which phone customers are about to leave?

When a customer cancels their contract, that's called **churn**. Winning a new customer costs far more than keeping one, so companies would like to know in advance who's about to go.

This notebook looks at 7,043 customers of a phone company and tries three ways of predicting it.

## What the data says before any model

Of the 7,043, about **1,869 left**, which is 27%. Two things stand out at once:

- **Those who left had been customers for 18 months on average, those who stayed for 38.** The first months are the dangerous ones.
- **They paid more per month,** $74 against $61.

That's most of the story already, and it took two lines of code.

## Preparing the data

Models want numbers, and the table is full of words like "Yes", "Fiber optic" and "Month-to-month". So:

1. **Every word column becomes a number.** "Yes" becomes 1, "No" becomes 0, and so on.
2. **Every column is rescaled** to the same range, so that a monthly charge of 118 doesn't outweigh a 0-or-1 column just by being bigger.
3. **A fifth of the customers are set aside** and never used for training. They're the exam.

## The three models and the catch

| Model | Share of predictions correct |
|---|---|
| Logistic regression | 82% |
| Naive Bayes | 76% |
| Decision tree | 81% |

Now the catch. **Only 27% of customers left. So a model that says "nobody leaves" is 73% right.** That's the number every result has to beat.

By that standard, 82% is a real improvement, but a small one. And look closer at the first model: of those who really left, it finds **56%**. It misses nearly half of them. The accuracy is held up by the easy cases.

That's why you should never judge this kind of task by accuracy alone.

## Try it yourself

```bash
git clone https://github.com/ralegionc/Exploratory-Data-Analysis-on-Telecom-Company-Churn-data
```

Open `BDA_Project.ipynb` in Jupyter or in Google Colab. You'll need the dataset, which is free:

[Telco Customer Churn on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

Put the CSV beside the notebook under the name `churn.csv` and run the cells from the top. A good first change: in the last model, try predicting "leaves" whenever the model is more than 30% sure instead of 50%, and see what it does to the two numbers above.

## What it can't tell you

- **It doesn't say *why* anybody left.** Expensive customers leave more often, but that may be the contract, the service or the person.
- **It's one company at one moment.**
- **No settings were tuned,** and nothing was checked over several splits of the data.

## Finding your way around the code

One notebook, top to bottom: load the data, look at it, draw a few charts, convert and rescale, then three models with a report after each.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) is the original short description of the project.
