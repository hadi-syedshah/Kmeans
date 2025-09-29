# K-means Clustering Analysis: Student Performance

## Overview
This project implements K-means clustering to analyze and group students based on their IQ scores and final marks. The algorithm identifies natural groupings in student performance data using scikit-learn's KMeans implementation.

## Features
- Custom dataset creation with IQ scores and final marks
- Elbow method implementation for optimal cluster determination
- K-means clustering with optimal K value
- Visualization of clusters and centroids
- Detailed data analysis and cluster assignments

## Dependencies
- Python 3.x
- pandas
- matplotlib
- scikit-learn

## Installation
```bash
pip install pandas matplotlib scikit-learn
```

## Usage
Run the script using Python:
```bash
python kmeansklearn.py
```

## Output
The script generates:
1. Initial dataset display
2. Elbow method plot for optimal K determination
3. Final cluster assignments
4. Visual representation of clusters with:
   - Color-coded student groups
   - Centroids marked as yellow stars
   - Clear labels for IQ Score and Final Marks axes

## Project Structure
- `kmeansklearn.py`: Main implementation file
- `README.md`: Project documentation
- `.gitattributes`: Git attributes file

## Algorithm Steps
1. Dataset creation with student performance metrics
2. Optimal cluster number determination using elbow method
3. K-means model training with optimal K value
4. Cluster visualization and analysis


