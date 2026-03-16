# SDD1004 – Personal Notes and Experiments

This repository contains personal notes, small experiments, and supporting material from my learning journey in the **SDD1004** course (causal inference, machine learning, and related topics).

---

### ate_ipw.ipynb
A small personal learning notebook about estimating the **Average Treatment Effect (ATE)** with **Inverse Probability Weighting (IPW)**.

It builds a synthetic causal dataset, fits a propensity score model, and compares:

- the true ATE
- a naive estimate
- the IPW estimate

to illustrate the effect of confounding and how inverse probability weighting corrects the bias.

---

### estimating_ate_using_backdoor_criterion.ipynb
A personal learning notebook illustrating how to estimate the **Average Treatment Effect (ATE)** using the **backdoor criterion** from causal inference.

The notebook:

- defines a causal DAG
- identifies valid backdoor paths
- derives the backdoor adjustment formula
- shows how the theoretical expression translates into an empirical estimator using a synthetic dataset

---

### sem_de_ie_te.ipynb

A small learning notebook exploring **Structural Equation Models (SEM)** and the decomposition of causal effects into:

- Direct Effect (DE)
- Indirect Effect (IE)
- Total Effect (TE)

The notebook defines a simple causal system with a confounder, treatment, mediator, and outcome.  
Using a synthetic dataset generated from the structural equations, it estimates the coefficients and reconstructs:

- the **direct effect**
- the **mediated (indirect) effect**
- the **total causal effect**

This illustrates how SEM can be used to understand **causal pathways and mediation effects** in a causal graph.

---


### latex/
A folder containing personal **LaTeX-exported course notes and exam preparation material** in PDF format.

#### Files

- `Note_de_cours_-_Preparation_Exam_Intra.pdf`  
  Exam preparation notes for the intra.

- `Note_de_cours_-_Formules_Fondamentales_-_Aide_Memoire.pdf`  
  A compact formula sheet / aide-mémoire with fundamental formulas.