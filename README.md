# Yield Curve PCA: A Numerical Analysis Approach to Level, Slope, and Curvature
This project applies numerical linear algebra concepts to analyze the US Treasury yield curve using Principal Component Analysis (PCA).
Instead of using a black-box PCA library, PCA is implemented from scratch via:
- Mean-centering the data
- Constructing the covariance matrix
- Eigen-decomposition of the covariance matrix
## Data
- Source: FRED (Federal Reserve Economic Data)
- Frequency: Daily
- Period: 1993 – Present
- Maturities: 3M, 6M, 1Y, 2Y, 5Y, 7Y, 10Y, 20Y, 30Y
## Methodology
1. Compute daily yield changes
2. Mean-center the data
3. Construct covariance matrix
4. Perform eigenvalue and eigenvector decomposition
5. Interpret:
   - PC1 → Level
   - PC2 → Slope
   - PC3 → Curvature
## Key Result
The first three principal components explain over 95% of the daily movements in the US Treasury yield curve, confirming the classical three-factor structure of fixed income markets.
## Visualizations
- Scree plot of eigenvalues
- PCA loading curves across maturities
- Interpretation of Level, Slope, and Curvature factors

## Tools
- Python
- NumPy
- Pandas
- Matplotlib
