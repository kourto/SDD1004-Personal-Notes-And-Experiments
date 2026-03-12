# SDD1004-Personal-Notes-And-Experiments

### ate_ipw.ipynb
A small personal learning notebook about estimating the Average Treatment Effect (ATE) with Inverse Probability Weighting (IPW).

$$
ATE_{IPW}
=
\frac{1}{n}\sum_{i=1}^n
\left(
\frac{T_i Y_i}{e(X_i)}
-
\frac{(1-T_i)Y_i}{1-e(X_i)}
\right)
$$

In plain text: `ATE_IPW = (1/n) * sum_i [T_i Y_i / e(X_i) - (1 - T_i) Y_i / (1 - e(X_i))]`

The notebook builds a simple synthetic causal dataset, fits a propensity score model, and compares the true ATE, a naive estimate, and the IPW estimate to show how confounding can bias causal effect estimation and how IPW helps correct for it.