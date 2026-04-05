# ECMM422 Machine Learning - Courseworks

Coursework assessments (CA1 and CA2) for the ECMM422 Machine Learning unit, 
completed as part of an MSc Data Science degree.

## Contents

### **CA1 - Foundational Machine Learning** (40% of grade) ✓ 100/100
- Data generation and visualization
- Data rebalancing and stratified splitting
- Model evaluation metrics and ROC analysis
- Linear classifiers and optimization
- K-Nearest Neighbors variants (KNN, Cost-Sensitive KNN, Group KNN, AutoGroup KNN)
- **8 questions, 100 marks total**

### **CA2 - Advanced Machine Learning** (60% of grade)
- Sequence generation and perturbation analysis
- Histogram vectorization and PCA for dimensionality reduction
- Ensemble methods: AdaBoost and Random Forest
- Multiclass classification with One-vs-One (OvO) strategy
- Learning curve analysis
- Sequence kernel methods and Multidimensional Scaling (MDS)
- Soft large margin kernel classifiers
- 2D sequence visualization
- **8 questions, 100 marks total**

## Quick Start

```bash
# Install dependencies
cd CW1  # or CW2
pip install -r requirements.txt

# Run notebooks
jupyter lab
```

Then open `ca1.ipynb` or `ca2.ipynb`

## File Structure

```
CA1/
├── ca1.ipynb                    # Main notebook with 8 questions
├── submission_utils.py          # Submission preparation utilities
├── requirements.txt             # Dependencies
├── proof_of_work/               # Session history logs
└── img*.png                     # Reference visualizations

CA2/
├── ca2.ipynb                    # Main notebook with 8 questions
├── submission_utils.py          # Submission preparation utilities
├── requirements.txt             # Dependencies (includes cvxopt)
├── proof_of_work/               # Session history logs
└── img*.png                     # Reference visualizations
```

## Dependencies

**Core Libraries** (both CA1 and CA2):
- `numpy>=1.24` - Numerical computing
- `scipy>=1.10` - Scientific utilities
- `matplotlib>=3.7` - Visualization
- `scikit-learn>=1.3` - Reference implementations
- `jupyter` and `jupyterlab` - Notebooks

**CA2 Additional**:
- `cvxopt` - Convex optimization for kernel methods

## Implementation Rules

- **No external ML libraries** for core algorithm implementations (NumPy, SciPy, Matplotlib only)
- Implement all algorithms from first principles
- Use vectorized NumPy operations for efficiency
- Scikit-learn used only for validation/comparison

## Environment Setup

```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Lab
jupyter lab
```

## Learning Outcomes

- Implement ML algorithms from scratch using NumPy
- Understand classifier evaluation metrics and performance analysis
- Apply ensemble methods for improved predictions
- Handle multiclass classification problems
- Work with kernel methods and advanced optimization
- Analyze learning curves and model behavior

---

**Degree**: MSc Data Science  
**Course**: ECMM422 Machine Learning  
**Institution**: University of Exeter  
**CA1 Score**: 100/100 ✓
