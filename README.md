# Actuarial Causal Inference Tutorial

<p class="tutorial-subtitle">From Risk Measurement to Risk Management</p>

This tutorial demonstrates how we can leverage modern causal machine learning (ML) and data science algorithms to infer causal effects from observational data. While standard ML performs very well at predicting outcomes, it often remains "causally blind" to the true risk drivers. By moving beyond passive risk measurement toward active and interventional risk management, we explore methods to quantify causal treatment effects in order to achieve effective risk mitigation. We apply this theory to actuarial use cases: assessing whether a health improvement programme is genuinely effective from purely observational data; and routing motor claims to the handler that minimises the combined ratio. Each demonstrates how naïve association misleads, and how causal inference can recover the unbiased effect of interest. We can then actively prevent losses before they occur or engage in effective disaster management.



## Introduction and overview
This study has been carried out for the working group "Data Science" of the Swiss Association of Actuaries SAV, see [https://www.actuarialdatascience.org](https://www.actuarialdatascience.org).

The historical responsibility of the actuary has always been to ensure financial and societal stability. By building a collective of insureds, insurance ensures that unforeseeable events do not destabilize society. Traditionally, we rely on identifying historical correlations in claims data to categorize and understand risk. With increasing availability of real-time data, advanced ML methods can perform predictive analytics, e.g., forecast disease trajectories or large losses.

Today, in the era of AI, actuarial data science evolves towards prescriptive analytics and effective disaster management. Causal inference allows us to leverage modern AI algorithms to infer causal effects from observational data. While predictive models identify which factors are associated with loss, active risk management also requires understanding the causal effect of an intervention: "If we implement this preventative measure, by how much will we actually reduce the expected loss?".

By identifying true causal risk drivers rather than mere symptoms, we move from passive risk measurement to active risk mitigation.

## Organisation

### Tutorial
The tutorial introduces foundational concepts of causal inference, as well as content on identification and inference of causal effects, to the validation of causal conclusions using sensitivity measures.

```{image} tutorial/figs/causal_workflow.svg

:width: 100%
```




### Actuarial Applications

The actuarial application notebooks put the workflow into practice using simulated data on industry-related problems.

- **{doc}`Observational data <application/observational_data>`**
  - **What and under which assumptions?** The average effect of a wellness programme on a health score. A DAG makes the adjustment assumptions explicit, and an unobserved confounder threatens exchangeability.
  - **How is the effect estimated?** Compare regression, weighting, doubly robust estimation and matching.
  - **How robust is the conclusion?** Use diagnostics, placebo tests and sensitivity analyses.

- **{doc}`Claims triage <application/claims_triage>`**
  - **What and under which assumptions?** The effect of specialist handling on claim costs, including how it varies by claim; identification assumes no unobserved confounding given claim features and sufficient overlap.
  - **How is the effect estimated?** Use double machine learning and a causal forest.
  - **How robust is the conclusion?** Assess sensitivity to unmeasured confounding.

- **{doc}`Health interventions <application/health_interventions>`**
  - **What and under which assumptions?** The effect of programme participation on mortality; the notebook simulates treatment and confounding.
  - **How is the effect estimated?** Compare double machine learning, meta-learners and other estimators.
  - **How robust is the conclusion?** Check simulated data and predictive models.

These applications illustrate how causal methods can support intelligent risk management: rather than only predicting who is at risk, we can estimate which interventions may reduce losses, for whom, and by how much. This helps actuaries target prevention programmes and allocate scarce claims-handling resources where they may have the greatest impact. The examples use simulated data; real-world decisions require credible causal assumptions and validation.

````{admonition} Setup: running the actuarial application notebooks on a Mac
:class: tip, dropdown
This tutorial runs locally with a self-contained Python environment. The steps below assume a **MacBook** with a terminal (and [VS Code](https://code.visualstudio.com/) or JupyterLab to open the notebook).

**1. Check you have Python 3.10+.** macOS ships an older Python, so install a current one if needed:

```bash
python3 --version          # need 3.10 or newer
brew install python@3.11   # if not, install via Homebrew (https://brew.sh)
```

**2. Create and activate a virtual environment** in the project folder (keeps these packages isolated):

```bash
cd path/to/causalinference
python3 -m venv .venv
source .venv/bin/activate   # prompt now shows (.venv)
```

**3. Install the packages this notebook needs:**

```bash
pip install --upgrade pip
pip install numpy pandas matplotlib seaborn scikit-learn networkx econml shap lightgbm
# or, if a requirements file is provided:
# pip install -r application/requirements.txt
```

**4. Register the environment as a Jupyter kernel** so you can pick it from the notebook:

```bash
pip install ipykernel jupyterlab
python -m ipykernel install --user --name claims-triage --display-name "Python (claims-triage)"
```

**5. Open the notebook and select the kernel.**
- *In VS Code:* open `claims_triage.ipynb`, click the **kernel picker** in the top-right, and choose **Python (claims-triage)** (or "Select Another Kernel → Python Environments → .venv").
- *In JupyterLab:* run `jupyter lab`, open the notebook, then **Kernel → Change Kernel → Python (claims-triage)**.

**6. Run it.** Execute the cells top to bottom (`Shift+Enter`, or *Run All*). The first import cell pulls in `econml` and `shap`; if it errors with *ModuleNotFoundError*, double-check that the selected kernel is the `.venv` you installed into.

> **Tip:** `econml` may print harmless numerical-overflow warnings during inference — they are silenced with `np.errstate(...)` where relevant and do not affect the results.
````


## Acknowledgements

We would like to thank Marco Breitig, Michael Mayer, and Jan Tilly for their comprehensive reviews and feedback that led to significant improvements of this tutorial. Furthermore, we would like to thank the [Data Science Working Group](https://www.actuarialdatascience.org) of the SAV for supporting this work.