# \# Electricity Load Forecasting

# 

# An end-to-end machine learning project investigating the impact of customer cohort selection on short-term electricity load forecasting.

# 

# \## Project Overview

# 

# Accurate electricity load forecasting is important for energy planning and resource allocation. However, changes in the customer base can introduce distribution shifts and make forecasting more challenging.

# 

# This project investigates whether a fixed customer cohort provides more predictable electricity consumption patterns than a changing customer population.

# 

# \## Dataset

# 

# The project uses the \[ElectricityLoadDiagrams20112014 dataset](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014) from the UCI Machine Learning Repository.

# 

# \- 370 electricity customers

# \- 51.9 million consumption measurements

# \- 15-minute measurement intervals

# \- Data collected between 2011 and 2014

# 

# Two customer groups are compared:

# 

# \- \*\*All Customers:\*\* All 370 customers, including customers with later activation.

# \- \*\*Fixed Cohort:\*\* 158 customers with positive consumption recorded before February 2011.

# 

# \## Methodology

# 

# The machine learning pipeline includes:

# 

# 1\. Data quality assessment and customer activation analysis

# 2\. Customer cohort selection

# 3\. Hourly load aggregation and exploratory data analysis

# 4\. Time-series feature engineering using lag features, rolling averages and calendar variables

# 5\. Chronological train-test splitting

# 6\. Persistence and seasonal naive baseline models

# 7\. Random Forest and Gradient Boosting regression

# 8\. Hyperparameter tuning with GridSearchCV and TimeSeriesSplit

# 9\. Evaluation on an unseen test set

# 10\. Daylight saving time sensitivity analysis

# 11\. Model explainability using impurity-based and permutation feature importance

# 

# \## Key Results

# 

# Gradient Boosting achieved the best forecasting performance for both customer groups.

# 

# | Metric | All Customers | Fixed Cohort |

# |---|---:|---:|

# | MAE (kW) | 4,140.62 | 1,570.27 |

# | RMSE (kW) | 5,936.90 | 2,220.40 |

# | Normalized MAE | 1.85% | 1.52% |

# | MAE improvement over seasonal baseline | 47.21% | 53.52% |

# 

# \### Main Findings

# 

# \- The fixed customer cohort achieved lower normalized forecasting errors.

# \- Gradient Boosting outperformed Random Forest and both baseline models on the test set.

# \- Changes in the customer population were associated with higher validation errors during periods of distribution shift.

# \- Historical electricity consumption was the most informative source of predictive features.

# 

# \## Technologies

# 

# \- Python 3.14.7

# \- Jupyter Notebook

# \- NumPy

# \- Pandas

# \- Scikit-learn

# \- Matplotlib

# \- Seaborn

# \- Git and GitHub

# 

# \## Installation and Usage

# 

# Clone the repository:

# 

# ```bash

# git clone https://github.com/nazlicanguner/electricity-load-forecasting.git

# cd electricity-load-forecasting

# ```

# 

# Create a virtual environment:

# 

# ```bash

# python -m venv .venv

# ```

# 

# Activate the environment on Windows:

# 

# ```powershell

# .\\.venv\\Scripts\\Activate.ps1

# ```

# 

# On macOS or Linux:

# 

# ```bash

# source .venv/bin/activate

# ```

# 

# Install the dependencies:

# 

# ```bash

# python -m pip install -r requirements.txt

# ```

# 

# Download the dataset from the UCI Machine Learning Repository, extract the archive and place `LD2011\_2014.txt` inside a `data` directory in the project root.

# 

# Launch Jupyter Notebook:

# 

# ```bash

# python -m notebook

# ```

# 

# Open `electricity\_load\_forecasting\_final.ipynb` and run all cells.

# 

# Note: Hyperparameter tuning is computationally intensive and may take considerable time depending on the available hardware.

# 

# \## Limitations and Future Work

# 

# \- The two customer cohorts represent different forecasting targets.

# \- Weather conditions and public holidays are not included as external features.

# \- The dataset contains daylight saving time irregularities.

# \- Further validation on recent electricity consumption data is required before production deployment.

# 

# Future work could explore customer-specific forecasting, additional external variables and model retraining strategies to address distribution shifts.

# 

# \## Repository Structure

# 

# \- `electricity\_load\_forecasting\_final.ipynb` — Final machine learning pipeline, analysis and results

# \- `requirements.txt` — Python package dependencies

# \- `README.md` — Project documentation

# \- `.gitignore` — Excluded files and directories

# 

# The raw dataset and virtual environment are excluded from version control.

# 

# \## Dataset Reference

# 

# Trindade, A. (2015). ElectricityLoadDiagrams20112014. UCI Machine Learning Repository.

# 

# https://doi.org/10.24432/C58C86

