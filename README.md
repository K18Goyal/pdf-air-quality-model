# PDF Estimation using Non-Linear Transformation — 102303610

**Student:** Khushi &nbsp;|&nbsp; **Roll Number:** 102303610

---

## Objective

The goal of this assignment is to apply a roll-number-based non-linear transformation on real-world air quality data and then estimate the parameters of a Gaussian-shaped Probability Density Function (PDF) from the transformed data.

---

## Dataset

| Field | Details |
|-------|---------|
| **Dataset** | India Air Quality Data |
| **Source** | Kaggle |
| **Link** | [India Air Quality Data](https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data) |
| **Feature Used** | NO₂ (Nitrogen Dioxide concentration), denoted as `x` |

---

## Roll Number Parameters

**Roll Number (r):** `102303610`

The transformation parameters are directly extracted from the roll number digits:

| Parameter | Value |
|-----------|-------|
| Amplitude (a) | 0.15 |
| Frequency (b) | 0.3 |

---

## Methodology

### Step 1 — Non-Linear Transformation

Every NO₂ reading `x` is transformed into a new variable `z` as follows:

$$z = x + 0.15 \cdot \sin(0.3x)$$

This adds a smooth sinusoidal perturbation to the original data, shaped by the roll number.

### Step 2 — PDF Estimation

The transformed variable `z` is modelled using a Gaussian-form PDF:

$$\hat{p}(z) = c \cdot e^{-\lambda(z-\mu)^2}$$

Parameters are estimated from the statistics of `z`:

| Parameter | Formula |
|-----------|---------|
| Mean (μ) | $\mu = \text{mean}(z)$ |
| Variance (σ²) | $\sigma^2 = \text{mean}((z - \mu)^2)$ |
| Lambda (λ) | $\lambda = \dfrac{1}{2\sigma^2}$ |
| Constant (c) | $c = \sqrt{\dfrac{\lambda}{\pi}}$ |

### Step 3 — Visualization

The learned PDF curve is plotted over the histogram of `z` to verify how well the model fits the data.

---

## Results

| Parameter | Value |
|-----------|------|
| μ (Mean) | 25.804484510102007 |
| λ (Lambda) | 0.0014602636800882865 |
| c (Normalization Constant) | 0.021559600316499977 |



---

## Repository Structure

```
PDF-NonLinear-Model/
├── Assignment_102303610.ipynb   # Jupyter Notebook with full code
└── README.md                    # Project documentation
```

---

## Tools & Technologies

- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib

---

## How to Run

```bash
pip install numpy pandas matplotlib
jupyter notebook Assignment_102303610.ipynb
```

---

## Conclusion

In this assignment, a PDF was estimated from real NO₂ air quality data after applying a roll-number-based non-linear transformation. The transformed variable `z` was modelled using a Gaussian-shaped exponential PDF. The parameters μ, λ, and c were computed using standard statistical formulas. The final PDF curve was verified visually against the histogram of `z`, confirming a reasonable fit to the data distribution.

---

*Submitted by: Khushi | Roll No. 102303610*