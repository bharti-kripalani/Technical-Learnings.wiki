# Machine Learning Notes

## Data Analysis with Pandas
- `df.head()`: Displays the first few rows of the dataset.  
- `df.info()`: Summary of the DataFrame, including non-null entries and data types.  
- `df.value_counts()`: Counts occurrences of unique values in a column.  
- `df.plot()`: For basic visualizations.  
- `df.drop()`: Removes missing rows or columns.  
- **Imputation**: Fills missing values; can use mean, median, or constant values via `df.fillna()`.  
- **Advanced imputation**: Using ML techniques like SMOTE or K-Nearest Neighbors (KNN). Use `fit_transform()` after initializing KNN.  
- `df.drop_duplicates()`: Removes duplicate rows.  

## Preprocessing
- `sklearn.preprocessing.Normalizer`: For normalization.  
- `sklearn.preprocessing.StandardScaler`: For standardization.  
- `sklearn.feature_selection`: Selects significant features using methods like Random Forest classifier to estimate feature importance.  

## ML Deployment
- **FastAPI**: Open-source stack for building ML APIs.  
- **Deployment Strategies**:
  - **Blue/Green Deployment**: Switch completely from one model to another.  
  - **Canary Deployment**: Gradually send a small percentage of users to the new model.  
  - **Shadow Deployment**: Send requests to both models simultaneously, but only old model responses are returned. Useful for validating new models; expensive if applied to all users.  

## ML System Reliability
- **Concept Drift**: Significant changes in the relationship between input and output features.  
- **CRISP-DM & Microsoft TDSP**: Frameworks for transparent, reproducible ML processes.  
- **Feature Store**: Stores features, metadata, versioning, and lineage; feeds data into experiments.  
- **Metadata Store**: Stores metadata about experiments.  
- **Model Registry**: Stores trained models and versions.  

## Hyperparameter Tuning
- **Grid Search**: Evaluates all possible parameter combinations.  
- **Random Search**: Evaluates random parameter options.  
- **Bayesian Search**: Updates belief about parameter distributions based on past trials.  

## Data & Model Management
- **Data Profiling**: Tools like Great Expectations.  
- **Data Versioning**: DVC.  
- **Model Storage**: Save models in PMML or Pickle formats.  

## ML Failures
- Example: Incorrect home value prediction causing $384M loss and 25% workforce layoff.  

## Pretrained Models
- **Model Zoo**: Pretrained models available online.  
- **AWS Marketplace**: Offers pretrained ML models.  
- **Hugging Face**: Platform for pretrained NLP models.  

## Python & Libraries
- **Data Handling**: Pandas, NumPy  
- **Visualization**: Matplotlib, Seaborn  
- **ML & Deep Learning**: Scikit-learn, TensorFlow, MXNet, PyTorch, Keras  
