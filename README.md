# Air Cargo Supply-Chain ML

> This project is **Episode 2: Five models, one cargo hold** of [Alpha Analyst](https://alpha-analyst.github.io/#ep-air-cargo-ml), my portfolio told as a manga.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-classifier-189FDD)

**▶ Try it now, no install:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Alpha-analyst/Air-cargo-supplyML/blob/main/aircargoMl.ipynb)

This project compares five machine-learning models on **20,000 air-cargo shipments**. Each model predicts a shipment's **mode of transport** from its cost, weight, volume, transit time, customs time, weather and handling needs.

## Dataset

`air cargo supplychain.csv` has 20,000 rows and 15 columns:

| Type | Columns |
|---|---|
| Shipment | Weight (kg), Volume (m³), Freight Cost (USD) |
| Timing | Transit Time (hours), Customs Clearance Time (hours), Day of Week |
| Conditions | Weather, Temperature-Sensitive, Perishable Goods |
| Outcome | Delay Status |
| **Target** | **Mode of Transport** |

The model leaves out identifiers (Shipment ID, origin and destination airport, carrier).

## Method

1. Clean the data and label-encode the categorical columns
2. Split 80/20 into training and test sets, then standardise features
3. Train Logistic Regression, a Decision Tree, a Random Forest, XGBoost, and Multiple Linear Regression as a baseline
4. Compare accuracy on the test set

## Results

| Model | Test accuracy |
|---|---|
| **Logistic Regression** | **69.6%** |
| Random Forest | 69.4% |
| XGBoost | 68.6% |
| Multiple Linear Regression (rounded) | 67.1% |
| Decision Tree | 51.6% |

**Takeaway:** the simple linear model does as well as the tree ensembles. That suggests the signal in these features is mostly linear, and that better feature engineering (cost per kg, route distance) would help more than a heavier model.

## Run it

The quickest way is the **Open in Colab** button above: the notebook loads the dataset straight from GitHub. To run it on your own machine:

```bash
git clone https://github.com/Alpha-analyst/Air-cargo-supplyML.git
cd Air-cargo-supplyML
pip install -r requirements.txt
jupyter notebook aircargoMl.ipynb
```

## Next steps

- [ ] Engineer features such as cost per kg, density, and route
- [ ] Tune hyperparameters with cross-validation
- [ ] Add a second model that predicts **Delay Status**
- [ ] Report a confusion matrix and F1 score, not only accuracy

## Author

<a href="https://github.com/Alpha-analyst"><img src="https://raw.githubusercontent.com/Alpha-analyst/Alpha-analyst/main/assets/avatar.png" width="60" align="left" style="margin-right:12px;border-radius:50%" alt="Subhadip Pal"></a>

**Subhadip Pal**, MBA (Business Analytics & Finance) · [GitHub](https://github.com/Alpha-analyst)
