# Concepts of Causal Inference

## Association is not Causation

A central lesson of statistics is that **correlation does not imply causation**. Two variables can be strongly associated without one causing the other. Classic examples include the correlation between ice cream sales and drowning rates (both driven by summer weather) or the correlation between the number of firefighters at a fire and the damage caused (both driven by fire severity).

In **actuarial science**, this distinction is especially consequential. Insurance data is inherently observational: policyholders are not randomly assigned to risk factors or interventions. A pricing model may find that policyholders who purchase additional coverage have higher claim rates - but this likely reflects **adverse selection** (high-risk individuals self-selecting into more coverage), not a causal effect of coverage on claims.

Confusing association with causation leads to flawed decisions:
- **Pricing:** Adjusting premiums based on a spurious predictor introduces cross-subsidisation.
- **Interventions:** A wellness programme that *appears* to reduce claims may simply attract healthier policyholders (**healthy user bias**).
- **Reserving:** Trend extrapolations based on confounded associations can systematically over- or under-reserve.

Causal inference provides the tools to move beyond "what predicts $Y$?" to "what happens to $Y$ if we intervene on $T$?" - the question that matters for decision-making ([Angrist & Pischke, 2015](https://doi.org/10.2307/j.ctt5vhbqm); [Python Causality Handbook, Ch. 1](https://matheusfacure.github.io/python-causality-handbook/01-Introduction-To-Causality.html)).

## Two Traditions of Causal Inference

Modern causal inference grew out of two complementary traditions ([Pearl, 2009](https://doi.org/10.1017/CBO9780511803161)), and this tutorial draws on both.

The **potential outcomes (or counterfactual) tradition** originates with [Neyman (1923; transl. 1990)](https://doi.org/10.1214/ss/1177012031), who introduced potential outcomes for randomised experiments, and was extended to observational studies by [Rubin (1974)](https://doi.org/10.1037/h0037350). The potential outcomes framework posits that for every unit $i$, there exist two potential outcomes: $Y_i(1)$, the outcome that *would* be observed if unit $i$ received treatment ($T=1$), and $Y_i(0)$, the outcome that *would* be observed under control ($T=0$). Only one of these is ever realised - the one corresponding to the treatment actually received - making the other a **counterfactual**. Causal effects are defined as contrasts between these potential outcomes (e.g. the unit-level effect $\tau_i = Y_i(1) - Y_i(0)$). Averaging over the population gives the average treatment effect (ATE), $\tau = \mathbb{E}[\tau_i] = \mathbb{E}[Y(1) - Y(0)]$. Causal inference is framed as a **missing-data problem**.


The **structural / graphical tradition** traces back to the path analysis of [Wright (1934)](https://doi.org/10.1214/aoms/1177732676) and was formalised by [Pearl (1995)](https://doi.org/10.1093/biomet/82.4.669), [2009](https://doi.org/10.1017/CBO9780511803161). It encodes causal assumptions in **directed acyclic graphs (DAGs)** and structural equations, making questions of confounding, adjustment, and identification graphically explicit.

```{figure} figs/two_traditions.svg
:width: 95%
:name: fig-two-traditions

The two pillars of causal inference. The potential outcomes framework (left) reasons about unit-level counterfactuals and the individual treatment effect $\tau_i = Y_i(1) - Y_i(0)$, i.e., the difference in outcomes for a treatment $T=1$ versus no treatment $T=0$; structural causal models (right) reason about the graph of causal mechanisms. The two approaches overlap and are used together throughout this tutorial.
```

The two languages overlap at the level of structural causal models: structural causal models can represent potential outcomes, while DAGs make causal relationships and intervention assumptions explicit ([Pearl, 2009](https://doi.org/10.1017/CBO9780511803161); [Richardson & Robins, 2014](https://doi.org/10.1214/14-STS485)). A list of reduced-form ignorability assumptions does not automatically pin down a unique DAG. We use **potential outcomes** to define estimands (Chapter {doc}`assumptions`) and **DAGs** to reason about which variables to adjust for (Chapter {doc}`graphical_models`).


### Treatments

A **treatment** (or intervention) is the variable whose causal effect we want to study. We denote it $T$.

In the simplest **binary** setting, $T$ takes values in $\{0, 1\}$, where $T=1$ indicates that the unit received the active treatment and $T=0$ indicates control (no treatment, placebo, or standard of care). The framework generalises to **multi-valued** ($T \in \{0,1,\dots,K\}$) and **continuous** treatments ($T \in \mathbb{R}$), though most of this tutorial focuses on the binary case.

A treatment must be a **well-defined intervention**: something that could, at least in principle, be manipulated or assigned to a unit. This is sometimes called the *"no causation without manipulation"* principle ([Rubin, 1974](https://doi.org/10.1037/h0037350); [Angrist & Pischke, 2015](https://doi.org/10.2307/j.ctt5vhbqm)). Vague or immutable attributes (e.g. "being older" or "being male") are problematic because it is unclear what it would mean to intervene on them, making the potential outcomes ill-defined.


### Propensity Score
The probability of receiving treatment given a set of observed covariates $X$, defined as:

$$
\pi(x) = \mathbb{P}(T=1 \mid X=x)
$$

The propensity score was introduced by [Rosenbaum & Rubin (1983)](https://doi.org/10.1093/biomet/70.1.41). For a practical introduction to propensity score methods, see [Austin (2011)](https://doi.org/10.1080/00273171.2011.568786).


### Assignment Mechanism

The **assignment mechanism** describes the process by which units come to receive a particular treatment. In a **randomised controlled trial** (RCT) the mechanism is known and controlled by the experimenter. In observational data, treatment is instead determined by factors such as self-selection, physician decisions, or policy rules - and these factors may themselves be related to the outcome (Wooldridge, 2012). Understanding (or modelling) the assignment mechanism is the central challenge of causal inference from observational data, and it is what the identification assumptions (consistency, positivity, exchangeability) are designed to address.

### Confounding

A **confounder** (or fork) $F$ is a variable that causally influences both the treatment assignment $T$ and the outcome $Y$. When confounders are present but not adjusted for, the **simple difference in outcomes (SDO)** between treated and control groups, $\mathbb{E}[Y \mid T=1] - \mathbb{E}[Y \mid T=0]$, is generally not the ATE: it mixes a causal term with a spurious *baseline* (selection) difference between the two groups - this is **confounding bias** (Wooldridge, 2012; [Angrist & Pischke, 2015](https://doi.org/10.2307/j.ctt5vhbqm)). As the decomposition below makes precise, without further assumptions the causal term isolated by the naive contrast is the average treatment effect *on the treated* (ATT), **not** the unconditional average treatment effect (ATE), and the residual equals pure confounding only under effect homogeneity ($\text{ATT} = \text{ATE}$). For a classic discussion of confounding via Simpson's Paradox, see [Pearl (2009, Ch. 6)](https://doi.org/10.1017/CBO9780511803161).

$$
\mathrm{SDO} \;=\; \underbrace{\mathbb{E}[Y \mid T=1] - \mathbb{E}[Y \mid T=0]}_{\text{observed difference}} \;=\; \underbrace{\mathbb{E}[Y(1) - Y(0) \mid T=1]}_{\text{ATT}} \;+\; \underbrace{\mathbb{E}[Y(0) \mid T=1] - \mathbb{E}[Y(0) \mid T=0]}_{\text{baseline (selection) bias}}
$$

Attributing the whole residual to confounding while calling the causal term the "ATE" would silently assume no treatment-effect heterogeneity - untenable in insurance, where high-risk self-selectors typically have differential effects ([Angrist & Pischke, 2009, Sec. 3.2](https://doi.org/10.1515/9781400829828)). The goal of causal inference methods (matching, weighting, regression adjustment, etc.) is to eliminate this bias by appropriately adjusting for the confounders.


### Randomised Controlled Trials
The **"gold standard"** for causal inference is the randomised controlled trial (RCT). Randomisation in treatment assignment ensures that treatment and control groups are as similar as possible, eliminating confounding and ensuring the treatment $T$ is independent of potential outcomes ([Rubin, 1974](https://doi.org/10.1037/h0037350); [Angrist & Pischke, 2015](https://doi.org/10.2307/j.ctt5vhbqm)).

```{figure} figs/rct_benchmark.svg
:width: 90%
:name: fig-rct-benchmark

In an RCT, treatment is assigned by chance, so both measured and unmeasured covariates are balanced across the treatment and control arms. This balance is what makes the simple difference in means an unbiased estimate of the causal effect.
```

Because randomisation makes $T \perp\!\!\!\perp (Y(1), Y(0))$ hold *by design*, the RCT is best understood as the **benchmark that observational methods try to emulate**. When we cannot randomise, the methods in this tutorial - matching, weighting, regression adjustment, and graphical reasoning - all aim to reconstruct, *conditional on covariates*, the covariate balance that randomisation would have produced automatically.

```{note}
:class: dropdown
RCTs are often infeasible in actuarial settings: we cannot randomly assign policyholders to claim, randomly grant coverage, or withhold a wellness programme for experimental purposes. Observational causal inference exists precisely to approximate the RCT benchmark from the data we *do* have.
```

### Observational Data
When treatment is not randomised, causal inference rests on the idea that - under the **Rubin Causal Model** ([Rosenbaum & Rubin, 1983](https://doi.org/10.1093/biomet/70.1.41)) and the assumption of ignorability - an observational study can be treated as a *conditionally randomised experiment*. This framing, and the assumptions that license it, are developed in {doc}`assumptions`.

## Fundamental Problem of Causal Inference
Using binary treatments, every unit $i$ has two **potential outcomes** - $Y_i(1)$ under treatment and $Y_i(0)$ under control - but only one can ever be observed. The observed outcome is the **factual**; the outcome under the alternative treatment is the **counterfactual**. Since we cannot reset time to see what would have happened to the same unit under a different treatment, it is impossible to directly calculate individual treatment effects $\tau_i = Y_i(1) - Y_i(0)$. This fundamental identification problem - the **Fundamental Problem of Causal Inference** - was named and formalised by [Holland (1986)](https://doi.org/10.1080/01621459.1986.10478354), building on the potential outcomes framework of [Rubin (1974)](https://doi.org/10.1037/h0037350), and is discussed in detail in [Angrist & Pischke (2015, Ch. 1)](https://doi.org/10.2307/j.ctt5vhbqm).

```{figure} figs/fundamental_problem.svg
:width: 80%
:name: fig-fundamental-problem

The fundamental problem of causal inference: for each unit we observe the outcome under the treatment actually received and never the counterfactual. Causal inference therefore targets *average* effects across units rather than individual-level effects.
```




### Identifiability
A causal effect is **identifiable** if it can be expressed purely in terms of the observed data distribution, given a set of structural assumptions.

The key distinction is between a **causal estimand** - defined via potential outcomes (e.g. the ATE defined above) - and a **statistical estimand** - a quantity computable from the observed data. Identifiability is the bridge: the assumptions of consistency, SUTVA, positivity, and exchangeability equate the two *at the conditional level*, $\mathbb{E}[Y(1) - Y(0) \mid X] = \mathbb{E}[Y \mid T=1, X] - \mathbb{E}[Y \mid T=0, X]$. The scalar ATE then follows by an outer expectation over $X$ (the standardisation / g-formula), $\mathbb{E}[Y(1) - Y(0)] = \mathbb{E}_X\big[\mathbb{E}[Y \mid T=1, X] - \mathbb{E}[Y \mid T=0, X]\big]$ - making estimation possible. For a formal treatment, see [Oxford: Causal Assumptions](https://www.stats.ox.ac.uk/~evans/APTS/causassmp.html) and [Hernán & Robins (2020, Ch. 2)](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/).

Identification of *heterogeneous* effects (CATEs) rests on these same assumptions applied conditionally on $X$; the associated estimators are developed in {doc}`heterogeneous_effects`.





## Causal Conclusions Rest on Untestable Assumptions
The bridge from a causal estimand to a statistical estimand is built entirely from **assumptions**, and the most important of them cannot be checked from the data alone. In particular, **exchangeability / no unobserved confounding** ({prf:ref}`exchangeability` in {doc}`assumptions`) is fundamentally untestable: the data are equally consistent with "no hidden confounder" and with "a hidden confounder we never measured" ([Rubin, 1974](https://doi.org/10.1037/h0037350); [Pearl, 2009](https://doi.org/10.1017/CBO9780511803161); [Hernán & Robins, 2020](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/)).

```{important}
:class: dropdown
No statistical procedure can *prove* a causal effect from observational data. Every estimate is conditional on assumptions that come from domain knowledge, not from the data. The role of the analyst is to (1) state these assumptions explicitly, (2) encode them in a DAG or potential outcomes model, and (3) probe how fragile the conclusions are when the assumptions are relaxed.
```

This is why **sensitivity analysis** is not optional but a core part of any credible causal study: rather than asking "is exchangeability true?", we ask "*how strong* would an unmeasured confounder have to be to overturn our conclusion?". These tools - E-values, Rosenbaum bounds, and partial-$R^2$ methods - are developed in {doc}`sensitivity_analysis`.


### Notation
Throughout this tutorial we adopt the following conventions. The symbols $X$, $T$, $Y$, and $Y(t)$ denote random variables for a unit drawn from the population. Let $D = \{(X_i, T_i, Y_i)\}_{i=1}^{n}$ denote the observed dataset; by convention, its entries use the same symbols for the realised covariates, treatment, and outcome of each unit $i$. The functions and estimands in the table are not random variables.

| Symbol | Meaning |
|--------|---------|
| $X$ | Random vector of observed covariates (patient/policyholder characteristics) |
| $T$ | Treatment assignment random variable (takes values in $\{0,1\}$ in the binary case) |
| $Y$ | Observed outcome random variable |
| $Y(1), Y(0)$ | Potential outcome random variables under treatment and control |
| $F$ | Fork / confounder (common cause affecting both $T$ and $Y$) |
| $C$ | Collider (common effect of two or more variables) |
| $M$ | Mediator (variable on the causal path from $T$ to $Y$) |
| $S$ | Sensitive attribute (protected characteristic, e.g. gender, ethnicity) |
| $U$ | Unmeasured / unobserved confounder |
| $I$ | Instrument (source of exogenous variation in $T$ that affects $Y$ only through $T$) |
| $\pi(x)$ | Propensity score: $\pi(x) = \mathbb{P}(T=1 \mid X=x)$ |
| $\mu(t,x)$ | Outcome model: $\mu(t,x) = \mathbb{E}[Y \mid T=t, X=x]$ |
| $m(x)$ | Marginal outcome regression: $m(x) = \mathbb{E}[Y \mid X=x]$ |
| $\tau(x)$ | Conditional average treatment effect (CATE): $\tau(x) = \mathbb{E}[Y(1) - Y(0) \mid X=x]$ |

Estimands are abbreviated **ATE** (average treatment effect), **ATT** (average treatment effect on the treated), **CATE** (conditional ATE), and **LATE** (local ATE, i.e. the complier effect); they are defined in {doc}`inference`.

