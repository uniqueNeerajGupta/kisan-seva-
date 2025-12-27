Majar
==============================

This is project which help to find best house and flat in your area using advance AI/MI feature

Project Organization
------------

    ├── LICENSE
    ├── Makefile           <- Makefile with commands like `make data` or `make train`
    ├── README.md          <- The top-level README for developers using this project.
    ├── data
    │   ├── external       <- Data from third party sources.
    │   ├── interim        <- Intermediate data that has been transformed.
    │   ├── processed      <- The final, canonical data sets for modeling.
    │   └── raw            <- The original, immutable data dump.
    │
    ├── docs               <- A default Sphinx project; see sphinx-doc.org for details
    │
    ├── models             <- Trained and serialized models, model predictions, or model summaries
    │
    ├── notebooks          <- Jupyter notebooks. Naming convention is a number (for ordering),
    │                         the creator's initials, and a short `-` delimited description, e.g.
    │                         `1.0-jqp-initial-data-exploration`.
    │
    ├── references         <- Data dictionaries, manuals, and all other explanatory materials.
    │
    ├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
    │   └── figures        <- Generated graphics and figures to be used in reporting
    │
    ├── requirements.txt   <- The requirements file for reproducing the analysis environment, e.g.
    │                         generated with `pip freeze > requirements.txt`
    │
    ├── setup.py           <- makes project pip installable (pip install -e .) so src can be imported
    ├── src                <- Source code for use in this project.
    │   ├── __init__.py    <- Makes src a Python module
    │   │
    │   ├── data           <- Scripts to download or generate data
    │   │   └── make_dataset.py
    │   │
    │   ├── features       <- Scripts to turn raw data into features for modeling
    │   │   └── build_features.py
    │   │
    │   ├── models         <- Scripts to train models and then use trained models to make
    │   │   │                 predictions
    │   │   ├── predict_model.py
    │   │   └── train_model.py
    │   │
    │   └── visualization  <- Scripts to create exploratory and results oriented visualizations
    │       └── visualize.py
    │
    └── tox.ini            <- tox file with settings for running tox; see tox.readthedocs.io


--------

<p><small>Project based on the <a target="_blank" href="https://drivendata.github.io/cookiecutter-data-science/">cookiecutter data science project template</a>. #cookiecutterdatascience</small></p>



data-preprocessing-flats.ipynb --> flats.csv --->flats_cleaned.csv

data-preprocessing-houses.ipynb -->houses.csv ---> houses_cleaned.csv

merge-flats-and-house.ipynb --> flats_cleaned.csv add  houses_cleaned.csv --->>gurgaon_properties

data-preprocessing-level-2.ipynb --->>> gurgaon_properties.csv --> gurgaon_properties_cleaned_v1.csv

feature-engineering.ipynb ---> gurgaon_properties_cleaned_v1.csv ---> gurgaon_properties_cleaned_v2.csv'

eda-univariate-analysis.ipynb ----> 'gurgaon_properties_cleaned_v2.csv' ----> 


outlier-treatment.ipynb --->gurgaon_properties_cleaned_v2.csv --->gurgaon_properties_outlier_treated

missing-value-imputation.ipynb 

-->>gurgaon_properties_outlier_treated--->>gurgaon_properties_missing_value_imputation.csv

feature-selection.ipynb -->>gurgaon_properties_missing_value_imputation.csv.-->>>>gurgaon_properties_post_feature_selection.csv


model-selection.ipynb --->>gurgaon_properties_post_feature_selection_v2.csv-->>