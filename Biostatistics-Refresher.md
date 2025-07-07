# Biostatistics Refresher

**Module 1.2: Biostatistics Refresher**  
**Prerequisites:** [DNA, RNA & Protein Basics](DNA-RNA-Protein-Basics)  
**Next:** [Intro to Biopython & Bioconductor](Intro-to-Biopython-and-Bioconductor)

---

## 1. Concept & Motivation

Statistical analysis underpins nearly every bioinformatics workflow—from identifying differentially expressed genes to modeling genotype–phenotype associations. In this module we’ll cover:

1. **Descriptive statistics**: mean, median, variance, standard deviation.  
2. **Data visualization**: histograms, boxplots.  
3. **Hypothesis testing**: two‐sample t‐test.  
4. **Simple linear regression**: fitting and interpreting a trend line.

---

## 2. Data Description

We’ll simulate two small datasets:

- **Group A** and **Group B**: expression values for a hypothetical gene under two conditions (50 samples each).  
- **X & Y**: paired continuous variables with a linear relationship plus noise.

All data are generated on‐the‐fly with NumPy, so you don’t need any external files.

---

## 3. Hands-On Code

> **Tip:** If you haven’t installed SciPy yet, run `!pip install scipy` in a notebook cell first.

### 3.1 Generate & Peek at Data
```python
import numpy as np
import pandas as pd

# Reproducible randomness
np.random.seed(42)

# Simulate expression values
groupA = np.random.normal(loc=5.0, scale=1.0, size=50)
groupB = np.random.normal(loc=6.0, scale=1.2, size=50)

# Build a DataFrame
df = pd.DataFrame({
    'Expression': np.concatenate([groupA, groupB]),
    'Group': ['A'] * 50 + ['B'] * 50
})

# Peek at the first 6 rows
df.head()
```
### Output:
![image](https://github.com/user-attachments/assets/ac367ee7-8aa5-47ee-bedb-349452f39b9e)

## 3.2 Descriptive Statistics
```python
# Aggregate mean, median, std, min, max by group
desc = df.groupby('Group')['Expression'].agg(['mean','median','std','min','max'])
desc
```
### Output:
![image](https://github.com/user-attachments/assets/01b4e78b-0c7e-4488-bab6-7acef43c6114)

## 3.3 Visualizing Distributions
```python
import matplotlib.pyplot as plt

# Histogram
plt.hist([groupA, groupB],
         bins=10,
         label=['Group A','Group B'],
         alpha=0.7)
plt.title("Expression Distributions")
plt.xlabel("Expression value")
plt.ylabel("Frequency")
plt.legend()
plt.tight_layout()
plt.show()

# Boxplot
df.boxplot(column='Expression', by='Group')
plt.title("Expression by Group")
plt.suptitle("")  # remove automatic title
plt.ylabel("Expression value")
plt.tight_layout()
plt.show()

```
![image](https://github.com/user-attachments/assets/cf30f5af-c3a4-4622-8f29-b99043e09382)
### Output:
![image](https://github.com/user-attachments/assets/c38f0858-e49f-4a64-b750-ae658265b13c)

![image](https://github.com/user-attachments/assets/24475abc-e719-41cc-aea7-b690c65bb461)

## 3.4 Two-Sample t-Test
```python
from scipy import stats

t_stat, p_val = stats.ttest_ind(groupA, groupB, equal_var=False)
print(f"T-statistic = {t_stat:.3f}")
print(f"P-value     = {p_val:.3e}")

### Output:
```text
T-statistic = -6.277
P-value     = 9.766e-09
```
**Interpretation:**
A low p-value (e.g. < 0.05) suggests a statistically significant difference in mean expression between the two groups.

