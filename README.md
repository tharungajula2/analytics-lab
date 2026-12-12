# Analytics Lab

Applied analytics and machine-learning studies in lending, forecasting, customer behaviour, and reinforcement learning. The index points to the code, notebooks, and evidence for each study.

## 🏦 Lending and banking

| Study | What it covers | Status |
| --- | --- | --- |
| [Retail Credit Risk](retail-credit-risk/) | A Python workflow spanning probability of default (PD), loss given default (LGD), exposure at default (EAD), model monitoring, and illustrative expected credit loss and capital calculations. | Prototype with synthetic tests |
| [12-month PD scorecard](credit_risk_corrected/) | A reference pipeline for dated outcomes, train-only binning, and a regularised logistic scorecard. | Synthetic-tested reference |
| [Credit risk capstone](Capstone_NIBM_Credit%20Risk%20Modeling%20%28PD%20Scorecard%29/) | Data preparation, PD modelling, and scorecard notebooks using mock lending data. | Historical notebooks |
| [SFB Risk Lab](sfb-risk-lab/) | A small banking prototype with synthetic customer, loan, and payment inputs. | Synthetic prototype |
| [ALM and treasury analytics](ALM_Project/) | A synthetic asset-liability management study with simplified net interest income and liquidity coverage calculations. | Proof of concept |

## 📈 Forecasting and model evaluation

| Study | What it covers | Status |
| --- | --- | --- |
| [Prescription forecasting](forecasting/) | Rolling backtests on monthly antidiabetic prescriptions, with simple forecasting baselines and a runnable evaluation. | Runnable evaluation |
| [Bank churn](churn_corrected/) | A reference comparison for churn modelling with explicit inputs, an auditable logistic model, and a preserved [historical notebook](BankChurnPrediction.ipynb). | Synthetic-tested reference |
| [CartPole reward shaping](cartpole_corrected/) | A paired comparison of policy-gradient training rewards across seeds, with configuration, tests, and recorded results. The [original experiments](Capstone_IISC_Reinforcement%20Learning%20-%20CartPole%20Optimization%20%28IISc%20Capstone%29/) are also preserved. | Paired experiment |

## 🗂️ Other studies

- [Employee retention and performance](Employee%20Retention%20%26%20Performance%20Analytics.ipynb)
- [Socioeconomic household classification](Socio_Economic_Household_Classification.ipynb)
- [Twitter sentiment analysis](Twitter%20Sentiment%20Analysis%20with%20NLP.ipynb)
- [Additional notebooks and studies](1_OTHER%20PROJECTS/)

The [technical blueprint](PROJECT_BLUEPRINT.md) describes the methods, data flow, and limitations of the studies. The repository is released under the [MIT License](LICENSE).
