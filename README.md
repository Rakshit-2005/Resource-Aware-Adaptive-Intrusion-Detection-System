# Resource-Aware Adaptive Intrusion Detection System

## Overview
This project implements a Resource-Aware Adaptive Intrusion Detection System (IDS) using online learning techniques. The system is designed to detect network intrusions in real-time while being adaptive to concept drift and resource-constrained environments.

## Features
- **Online Learning**: Utilizes streaming data processing for real-time intrusion detection
- **Drift Detection**: Implements ADWIN algorithm for detecting concept drift in data streams
- **Dynamic Feature Pruning**: Automatically identifies and removes less important features to optimize performance
- **Multi-Expert Ensemble**: Combines multiple specialized models for improved accuracy
- **Resource-Aware Scheduling**: Monitors and manages computational resources (CPU, memory) during model training and inference
- **Incremental Explainability**: Provides explanations for model decisions in real-time
- **Adaptive Random Forest**: Core machine learning model that adapts to changing data patterns

## Dataset
The project uses the CICIDS2017 dataset (sampled version: `Dataset_cicids_sample.csv`) for training and evaluation. This dataset contains network traffic features labeled for intrusion detection.

## Project Structure
- `CodePart_Online_Learning_IDS.ipynb`: Main Jupyter notebook containing the complete implementation
- `Dataset_cicids_sample.csv`: Sample dataset for training and testing
- `PPT_IDS.pdf`: Project presentation slides
- `Readme_IDS.pdf`: Detailed project documentation
- `Research_Paper_IDS.pdf`: Academic paper on the methodology
- `TA_Report_IDS.pdf`: Teaching assistant evaluation report

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Rakshit-2005/Resource-Aware-Adaptive-Intrusion-Detection-System.git
   cd Resource-Aware-Adaptive-Intrusion-Detection-System
   ```

2. Install required Python packages:
   ```bash
   pip install pandas numpy scikit-learn river matplotlib seaborn psutil
   ```

## Usage
1. Open the Jupyter notebook:
   ```bash
   jupyter notebook CodePart_Online_Learning_IDS.ipynb
   ```

2. Run the cells sequentially to:
   - Load and preprocess the dataset
   - Train the online learning model
   - Detect concept drift
   - Perform feature pruning
   - Evaluate the ensemble system
   - Generate performance metrics and visualizations

## Key Components
1. **Data Preprocessing**: Feature scaling, encoding categorical variables
2. **ADWIN Drift Detection**: Monitors data distribution changes
3. **Dynamic Feature Importance**: Calculates and updates feature relevance
4. **Multi-Expert Specialist Ensemble**: Combines Naive Bayes and Hoeffding Tree models
5. **Resource-Aware Scheduling**: Manages model training based on system resources
6. **Incremental Explainability**: Provides feature importance explanations
7. **Final Evaluation**: Comprehensive performance analysis with ablation studies

## Results
The system demonstrates:
- Adaptive learning capability in the presence of concept drift
- Reduced computational overhead through feature pruning
- Improved detection accuracy with ensemble methods
- Real-time processing suitable for production IDS deployment

## Dependencies
- Python 3.7+
- pandas
- numpy
- scikit-learn
- river (online learning library)
- matplotlib
- seaborn
- psutil

## License
This project is for educational and research purposes.

## Authors
Group 18: BT23CSD050, 51, 56, 62