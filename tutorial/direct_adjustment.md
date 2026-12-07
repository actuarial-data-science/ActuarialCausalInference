# Direct Adjustment

*Estimating $\mathbb{E}[Y(t)]$ by modelling the outcome, the treatment, or both.*

Direct-adjustment estimators recover the average treatment effect by explicitly modelling the relationship between covariates $X$, treatment $T$, and outcome $Y$. They span a spectrum: from a single *outcome model* (G-computation), through *propensity-score* methods that model treatment assignment (matching and inverse-probability weighting), to estimators that combine an outcome model with a propensity model for robustness (augmented inverse probability weighting (AIPW) and targeted maximum likelihood estimation (TMLE)), and *orthogonal* machine-learning estimators that remain valid under flexible nuisance models (Double Machine Learning (DML)). All share the same identification backbone - unconfoundedness given $X$ and {ref}`overlap` - and target $\mathbb{E}[Y(t)]$ by adjustment alone. The figure below shows the common causal structure these estimators exploit.

```{figure} figs/dag_doubly_robust.svg
:width: 70%
:name: fig-dr-dag

Causal structure underlying adjustment-based regression estimators. The covariates $X$ confound the treatment–outcome relationship through the *propensity model* $\pi(X) = \mathbb{P}(T = 1 \mid X)$ and the *outcome model* $\mu(t,x) = \mathbb{E}[Y \mid T=t, X=x]$. Doubly robust estimators combine both to estimate the causal effect $\tau$.
```

```{note}
The algorithms below return *point* estimates $\hat{\tau}$. For the accompanying **standard errors and confidence intervals** - influence-function variance for AIPW/TMLE/DML, the bootstrap for matching, and the sandwich/weighted variance for IPW - see the *Uncertainty Quantification* section of {doc}`inference`.
```

## Outcome Regression and G-computation

The simplest regression adjustment fits a single outcome model $\hat{\mu}(t, x) = \mathbb{E}[Y \mid T = t, X = x]$ and contrasts its predictions under treatment and control, averaged over the covariate distribution. This is the *parametric g-formula* of [Robins (1986)](https://doi.org/10.1016/0270-0255(86)90088-6) (see [Hernán & Robins (2020)](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/) for a modern treatment), and it serves as the conceptual baseline on which the doubly robust and orthogonal estimators below build.

```{prf:algorithm} G-computation (Outcome Regression)
:label: alg-gcomp
:class: dropdown

**Inputs** Data $D = \{X, T, Y\}$, ML learner $\mathcal{L}_Y$ (for outcome)

**Outputs** Estimated ATE $\hat{\tau}$

1. Fit outcome model $\hat{\mu}(t, x) = \mathcal{L}_Y(Y \sim T, X)$ on $D$
2. For every observation $i$:
	1. Predict counterfactual outcomes $\hat{\mu}(1, x^{(i)})$ and $\hat{\mu}(0, x^{(i)})$
3. Average the contrast: $\hat{\tau} = \frac{1}{n}\sum_{i=1}^{n}\left[\hat{\mu}(1, x^{(i)}) - \hat{\mu}(0, x^{(i)})\right]$
4. Return estimated treatment effect $\hat{\tau}$
```

G-computation is consistent only if the outcome model is correctly specified. Because a misspecified $\hat{\mu}$ propagates directly into the estimate, it motivates the *doubly robust* estimators that add a second line of defence through the propensity score.

## Propensity Score Definition
The **propensity score** $\pi(x) = \mathbb{P}(T = 1 \mid X = x)$ - the probability of receiving treatment given the observed covariates $X$, introduced by [Rosenbaum & Rubin (1983)](https://doi.org/10.1093/biomet/70.1.41) and defined in {doc}`concepts` - reduces high-dimensional control variables into a single score in order to achieve covariate balance.

(overlap)=
### Overlap (Common Support)
Propensity score methods are only valid where treated and control units are actually *comparable*. This requirement is the empirical counterpart of the positivity assumption ({prf:ref}`positivity`): for every covariate profile $x$, both treatment arms must have a positive (non-zero) probability of being observed,

$$0 < \pi(x) < 1 \quad \text{for all } x .$$

The range of covariates where this holds - where the propensity score distributions of the treated ($T=1$) and control ($T=0$) groups overlap - is called the region of **common support** (or *overlap*). When $\pi(x)$ approaches $0$ or $1$ for some covariate profile, there are no comparable units in the opposite group: matching finds no partner to pair with, and inverse-probability weights explode. In practice, overlap is diagnosed by inspecting the distribution of the estimated scores $\hat{\pi}(x)$ in each treatment group.

A lack of overlap can stem from two qualitatively different sources, and the distinction dictates the appropriate response ([Hernán & Robins, 2020](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/), Ch. 3; [Crump et al., 2009](https://doi.org/10.1093/biomet/asn055)):

- **Structural zeros** - the covariate profile has *no theoretical chance* of appearing in one arm, e.g. an insurance programme with a hard eligibility rule. The causal effect is *not identified* for those units, and no matching or weighting can recover it; the target population must be redefined to the region where both arms are possible.
- **Empirical near-violations** - overlap holds in the population, but finite-sample sparsity leaves some regions thinly populated. Overlap weighting ([Li, Morgan & Zaslavsky, 2018](https://doi.org/10.1080/01621459.2016.1260466)), trimming, or restricting to the estimated common-support region ([Crump et al., 2009](https://doi.org/10.1093/biomet/asn055)) stabilise estimation here.

## Propensity Score Matching
Matching focuses on creating "apples-to-apples" comparisons by pairing treated units with similar control units. This algorithm typically estimates the Average Treatment Effect on the Treated (ATT).

```{prf:algorithm} Propensity Score Matching
:label: alg-psm
:class: dropdown

**Inputs** Data $D$ with covariates $X$, treatment $T$, and outcome $Y$; Caliper $\delta$

**Outputs** Estimated ATT $\hat{\tau}_{ATT}$

1. **Estimate Propensity Scores**
	1. Train model $\mathbb{P}(T = 1 \mid X)$ (e.g., Logistic Regression) on $D$
	2. Compute $\hat{\pi}(x_i)$ for all individuals $i$ *(Probability of treatment)*

2. **Match Units**
	1. Split $D$ into Treated group $\mathcal{T}$ and Control group $\mathcal{T}_0$
	2. Initialize empty matched set $\mathcal{M} = \emptyset$
	3. For each unit $i \in \mathcal{T}$:

		1. Find unit $j \in \mathcal{T}_0$ that minimises $|\hat{\pi}(x_i) - \hat{\pi}(x_j)|$
		2. If $|\hat{\pi}(x_i) - \hat{\pi}(x_j)| \leq \delta$: *(Apply caliper distance)*

			1. Add pair $(i, j)$ to $\mathcal{M}$
			2. *Optional:* Remove $j$ from $\mathcal{T}_0$ *(Matching without replacement)*

3. **Estimate Effect**
	1. $\hat{\tau}_{ATT} = \frac{1}{|\mathcal{M}|} \sum_{(i,j) \in \mathcal{M}} (Y_i - Y_j)$
	2. Return $\hat{\tau}_{ATT}$
```


## Inverse Propensity Score Weighting
Weighting uses Inverse Probability Weighting (IPW) to create a "pseudo-population" where the treatment is independent of measured covariates. This approach is often used to estimate the Average Treatment Effect (ATE) for the entire population ([Austin, 2011](https://doi.org/10.1080/00273171.2011.568786)). This independence, however, is achieved *only if the propensity model $\hat{\pi}(x)$ is correctly specified* (and overlap holds): IPW is **singly robust** - consistent only if $\hat{\pi}(x)$ is correct. Under a misspecified propensity model (e.g. a logistic fit omitting a relevant covariate or non-linear interaction) the reweighted sample does *not* balance $X$, and the ATE estimate is biased - sometimes severely ([Kang & Schafer, 2007](https://doi.org/10.1214/07-STS227); [Lunceford & Davidian, 2004](https://doi.org/10.1002/sim.1903), Thm. 1). Doubly robust estimators (AIPW) relax this by staying consistent if *either* the propensity or the outcome model is correct.

```{prf:algorithm} Propensity Score Weighting
:label: alg-psw
:class: dropdown

**Inputs** Data $D$ with covariates $X$, treatment $T$, and outcome $Y$

**Outputs** Estimated ATE $\hat{\tau}_{ATE}$

1. **Estimate Propensity Scores**
	1. Train model $\mathbb{P}(T = 1 \mid X)$ to obtain $\hat{\pi}(x_i)$
	2. *Optional:* Clip scores (e.g., $[0.05, 0.95]$) to avoid extreme weights

2. **Calculate IPW Weights**
	1. For each unit $i$ in $D$:

		1. If $T_i = 1$: $w_i = \frac{1}{\hat{\pi}(x_i)}$ *(Weight for Treated)*
		2. Else: $w_i = \frac{1}{1 - \hat{\pi}(x_i)}$ *(Weight for Control)*

3. **Estimate Effect**
	1. $\hat{Y}_1 = \frac{\sum T_i Y_i w_i}{\sum T_i w_i}$ *(Weighted mean for Treated)*
	2. $\hat{Y}_0 = \frac{\sum (1-T_i) Y_i w_i}{\sum (1-T_i) w_i}$ *(Weighted mean for Control)*
	3. $\hat{\tau}_{ATE} = \hat{Y}_1 - \hat{Y}_0$
	4. Return $\hat{\tau}_{ATE}$
```

```{prf:proof}
:class: dropdown

We want to briefly prove that - under consistency, exchangeability, and positivity ($\pi(X) > 0$, so the weights $1/\pi(X)$ are well-defined) - weighting the observed outcomes $Y$ by the inverse of the propensity score $\pi(X)$ for the treated group recovers the mean *potential* outcome $\mathbb{E}[Y(1)]$.

$$
\mathbb{E}\left[ \frac{T Y}{\pi(X)} \right] = \mathbb{E}[Y(1)]
$$

We first condition on the baseline covariates $X$, and then take the outer expectation over the distribution of $X$:

$$
\mathbb{E}\left[ \frac{T Y}{\pi(X)} \right] = \mathbb{E}\left[ \mathbb{E}\left[ \frac{T Y}{\pi(X)} \;\middle|\; X \right] \right]
= \mathbb{E}\left[ \frac{1}{\pi(X)} \mathbb{E}[T Y \mid X] \right]
$$

By consistency, when $T = 1$, the observed outcome $Y$ is identical to $Y(1)$. When $T = 0$, the term $T Y$ is 0. Thus, we can substitute $T Y$ with $T Y(1)$:

$$
\mathbb{E}\left[ \frac{1}{\pi(X)} \mathbb{E}[T Y \mid X] \right] = \mathbb{E}\left[ \frac{1}{\pi(X)} \mathbb{E}[T Y(1) \mid X] \right]
$$

Because treatment assignment $T$ is independent of the potential outcome $Y(1)$ once we condition on $X$, the joint expectation factors into the product of their individual conditional expectations:

$$
\mathbb{E}\left[ \frac{1}{\pi(X)} \mathbb{E}[T Y(1) \mid X] \right] = \mathbb{E}\left[ \frac{1}{\pi(X)} \mathbb{E}[T \mid X] \mathbb{E}[Y(1) \mid X] \right]
$$

By definition, the conditional expectation of a binary indicator variable $T$ given $X$ is its probability of occurring, which is the propensity score $\pi(X)$:

$$
\mathbb{E}[T \mid X] = \mathbb{P}(T = 1 \mid X) = \pi(X)
$$

Substituting $\pi(X)$ back into our equation:

$$
\mathbb{E}\left[ \frac{1}{\pi(X)} \pi(X) \mathbb{E}[Y(1) \mid X] \right] = \mathbb{E}\big[\mathbb{E}[Y(1) \mid X]\big]
$$

Using the Law of Iterated Expectations again, the inner expectation collapses, leaving the marginal expectation:

$$
\mathbb{E}\big[\mathbb{E}[Y(1) \mid X]\big] = \mathbb{E}[Y(1)]
$$
```

## Interactive Comparison: Matching vs. Weighting
The interactive figure below applies both methods to a single simulated dataset with covariates $X$, treatment $T$, and outcome $Y$, where the true treatment effect is known. Use it to build intuition for how the two estimators behave:

- **Confounding strength** - increase it to make the treated and control groups less alike. Watch the propensity score distributions pull apart and the region of {ref}`overlap` shrink.
- **Matching caliper** $\delta$ - widen or tighten the maximum propensity gap allowed within a pair, and see how many treated units get matched versus discarded.
- **New sample** - redraw the data to see the sampling variability of each estimate.

The panels let you compare, on the same data, (1) propensity score overlap, (2) the matched pairs formed by Propensity Score Matching (PSM), and (3) the inverse-probability-weighted points used by IPTW. The summary cards contrast the naïve difference in means against the PSM estimate of the ATT ($\hat{\tau}_{ATT}$) and the IPTW estimate of the ATE ($\hat{\tau}_{ATE}$), each benchmarked against its *own* target - the PSM estimate against the true ATT, the IPTW estimate against the true ATE. Because assignment is positively confounded, the treated are drawn from higher-effect strata, so the true ATT exceeds the true ATE; benchmarking PSM against the ATE would wrongly make it look upward-biased as confounding grows.

The two sliders set the green terms below - the **confounding strength** $\beta$ in the treatment-assignment model and the **matching caliper** $\delta$ in the pairing rule:

$$
\text{logit}(\pi(x)) = 0.3 + \textcolor{#7d9f17}{\beta}\, x_1 - 0.5\, x_2,
\qquad
\text{match } (i, j) \iff \bigl|\pi(x_i) - \pi(x_j)\bigr| \le \textcolor{#7d9f17}{\delta}
$$

The complete model is given by:

$$
X_1 \sim \mathcal{N}(0,1.5^2),\qquad X_2 \sim \text{Uniform}(-1, 1)
$$

$$
T \mid X_1, X_2 \sim \text{Bernoulli}(\pi(X)),\qquad \varepsilon \sim \mathcal{N}(0,2.5^2) 
$$

$$
Y = 1.5 + 0.8X_1 + 0.6X_2 + (2 + 0.2X_1 - 0.1X_2)T+\varepsilon
$$

```{admonition} Structural Equation Models
:class: note

The four equations above are an instance of a **Structural Equation Model (SEM)**.
Each equation assigns a *cause* to a variable: $X_1$ and $X_2$ are exogenous inputs, $T$ is determined by the covariates through the propensity score, and $Y$ is determined by $T$, the covariates, and noise.
Crucially, the equation for $Y$ encodes the *causal mechanism* - changing $T$ from 0 to 1 shifts $Y$ by $(2 + 0.2X_1 - 0.1X_2)$, regardless of how $T$ came to take that value.
This is what Pearl's **do-calculus** notation distinguishes as $\Pr(Y \mid do(T{=}1))$ versus the purely observational $\Pr(Y \mid T{=}1)$.

In an SEM, the **treatment effect heterogeneity** is explicit: the coefficient on $T$ depends on $X_1$ and $X_2$, so the ATT and ATE differ whenever the treated and untreated groups occupy different parts of the covariate space - exactly the situation the confounding-strength slider demonstrates.
```


```{raw} html
<iframe id="psm-iptw" src="../figure/psm_iptw_explainer.html?v=20260610d"
        style="width:100%; border:none; height:1500px;"
        title="PSM vs IPTW interactive explainer"></iframe>
<script>
(function () {
  var iframe = document.getElementById('psm-iptw');

  // Resolve the book's current theme: data-mode is auto|light|dark.
  function currentTheme() {
    var root = document.documentElement;
    // data-theme holds the *resolved* light|dark value (preferred).
    var theme = root.getAttribute('data-theme');
    if (theme === 'light' || theme === 'dark') return theme;
    var mode = root.getAttribute('data-mode') || 'auto';
    if (mode === 'light' || mode === 'dark') return mode;
    return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
  }
  function sendTheme() {
    if (iframe && iframe.contentWindow) {
      iframe.contentWindow.postMessage({ type: 'set-theme', value: currentTheme() }, '*');
    }
  }

  window.addEventListener('message', function (e) {
    if (!e.data) return;
    if (e.data.type === 'psm-iptw-height') {
      iframe.style.height = (e.data.height + 20) + 'px';
    } else if (e.data.type === 'psm-iptw-ready') {
      sendTheme();
    }
  });

  // Re-send whenever the book theme toggle flips data-mode or data-theme.
  new MutationObserver(sendTheme).observe(document.documentElement, {
    attributes: true, attributeFilter: ['data-mode', 'data-theme']
  });
  // Re-send when the OS theme changes while the book is in "auto" mode.
  window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', sendTheme);

  iframe.addEventListener('load', sendTheme);
  sendTheme();
})();
</script>
```

## Doubly Robust Estimation: AIPW and TMLE

Doubly robust estimators combine the outcome model $\hat{\mu}(t, x)$ with the propensity model $\hat{\pi}(x)$ so that the estimate is consistent if *either* model is correctly specified - a property that single-model approaches lack. The *Augmented Inverse Probability Weighting* (AIPW) estimator of [Robins, Rotnitzky & Zhao (1994)](https://doi.org/10.1080/01621459.1994.10476818) augments the G-computation estimate with an inverse-propensity-weighted residual correction; [Bang & Robins (2005)](https://doi.org/10.1111/j.1541-0420.2005.00377.x) extended the doubly robust framework to causal inference, and [van der Laan & Rubin (2006)](https://doi.org/10.2202/1557-4679.1043) introduced *Targeted Maximum Likelihood Estimation* (TMLE) as a substitution-based alternative with the same robustness guarantee. The AIPW score is already Neyman-orthogonal (proved in the next section); DML's distinctive contribution is **cross-fitting** together with the rate conditions ($o_p(n^{-1/4})$ on each nuisance) that license plugging in flexible ML learners. In its *interactive-model* form DML is AIPW with cross-fitted ML nuisances, whereas the *partially-linear* form presented below is Robinson's residual-on-residual estimator.

```{prf:algorithm} Augmented Inverse Probability Weighting (AIPW)
:label: alg-aipw
:class: dropdown

**Inputs** Data $D = \{X, T, Y\}$, ML learners $\mathcal{L}_Y$ (outcome), $\mathcal{L}_T$ (treatment)

**Outputs** Doubly robust ATE estimate $\hat{\tau}$

1. Fit nuisance models (with cross-fitting): outcome $\hat{\mu}(t, x) = \mathcal{L}_Y(Y \sim T, X)$ and propensity $\hat{\pi}(x) = \mathcal{L}_T(T \sim X)$
2. For every observation $i$, form the doubly robust score *(G-computation plus IPW residual correction)*

	$$\hat{\psi}^{(i)} = \hat{\mu}(1, x^{(i)}) - \hat{\mu}(0, x^{(i)}) + \frac{T^{(i)}\,(Y^{(i)} - \hat{\mu}(1, x^{(i)}))}{\hat{\pi}(x^{(i)})} - \frac{(1 - T^{(i)})\,(Y^{(i)} - \hat{\mu}(0, x^{(i)}))}{1 - \hat{\pi}(x^{(i)})}$$

3. Average the scores: $\hat{\tau} = \frac{1}{n}\sum_{i=1}^{n}\hat{\psi}^{(i)}$
4. Return estimated treatment effect $\hat{\tau}$ *(consistent if either $\hat{\mu}$ or $\hat{\pi}$ is correct)*
```

### Neyman Orthogonality of the AIPW Score

The AIPW estimator averages the doubly robust scores $\hat{\psi}^{(i)}$ defined in
Step 2 of {prf:ref}`alg-aipw`. In expectation, the score is a moment condition
$\mathbb{E}[\psi(\theta_0, \eta_0)] = 0$, where

$$
\psi(\theta, \eta) = \underbrace{\mu(1,X) - \mu(0,X)}_{\text{plug-in term}}
+ \underbrace{\frac{T(Y - \mu(1,X))}{\pi(X)}
- \frac{(1-T)(Y - \mu(0,X))}{1-\pi(X)}}_{\text{augmentation term}} - \theta
$$

with nuisance parameter $\eta = (\mu, \pi)$, where
$\mu(t,x) = \mathbb{E}[Y \mid T=t, X=x]$ and $\pi(x) = \mathbb{P}(T=1 \mid X=x)$.
The score is **Neyman orthogonal** at $(\theta_0, \eta_0)$ if the
derivative of the expected score with respect to $\eta$, evaluated at the truth,
vanishes in every direction:

$$
\partial_\eta\,\mathbb{E}\!\left[\psi(\theta_0,\,\eta_0)\right][\eta - \eta_0] = 0
\qquad \text{for all } \eta.
$$

Since $\eta = (\mu, \pi)$, we verify this separately for each component.

```{prf:proof}
:class: dropdown

We show that both $\partial_\mu\,\mathbb{E}[\psi][\delta_\mu] = 0$ and
$\partial_\pi\,\mathbb{E}[\psi][\delta_\pi] = 0$ at the truth $\eta_0 = (\mu, \pi)$,
for arbitrary directions $\delta_\mu = \tilde{\mu} - \mu$ and
$\delta_\pi = \tilde{\pi} - \pi$.

**Part 1: Derivative with respect to $\mu$.**

The derivative of $\mathbb{E}[\psi]$ in direction $\delta_\mu$ is:

$$
\partial_\mu\,\mathbb{E}[\psi][\delta_\mu]
= \mathbb{E}\!\left[
    \delta_\mu(1,X) - \delta_\mu(0,X)
    - \frac{T\,\delta_\mu(1,X)}{\pi(X)}
    + \frac{(1-T)\,\delta_\mu(0,X)}{1 - \pi(X)}
\right]
$$

Apply the law of iterated expectations, conditioning on $X$:

$$
= \mathbb{E}_X\!\left[
    \delta_\mu(1,X)\left(1 - \frac{\mathbb{E}[T \mid X]}{\pi(X)}\right)
    - \delta_\mu(0,X)\left(1 - \frac{\mathbb{E}[1-T \mid X]}{1-\pi(X)}\right)
\right]
$$

Since $\mathbb{E}[T \mid X] = \pi(X)$ and $\mathbb{E}[1-T \mid X] = 1-\pi(X)$
both fractions equal one, so:

$$
= \mathbb{E}_X\!\left[
    \delta_\mu(1,X)\cdot 0 - \delta_\mu(0,X) \cdot 0
\right] = 0.
$$

**Part 2: Derivative with respect to $\pi$.**

The derivative of $\mathbb{E}[\psi]$ in direction $\delta_\pi$ is obtained
by replacing $\pi$ with $\pi + t\,\delta_\pi$ and differentiating at $t=0$,
using $\frac{d}{dt}\frac{1}{\pi + t\delta_\pi}\big|_{t=0} = -\frac{\delta_\pi}{\pi^2}$:

$$
\partial_\pi\,\mathbb{E}[\psi][\delta_\pi]
= -\mathbb{E}\!\left[
    \frac{T\,(Y - \mu(1,X))\,\delta_\pi(X)}{\pi(X)^2}
\right]
+ \mathbb{E}\!\left[
    \frac{(1-T)\,(Y - \mu(0,X))\,\delta_\pi(X)}{(1-\pi(X))^2}
\right]
$$

Apply iterated expectations to the first term, conditioning on $X$:

$$
\mathbb{E}\!\left[\frac{T\,(Y-\mu(1,X))\,\delta_\pi(X)}{\pi(X)^2}\right]
= \mathbb{E}_X\!\left[\frac{\delta_\pi(X)}{\pi(X)^2}
\cdot\mathbb{E}[T\,(Y - \mu(1,X)) \mid X]\right]
$$

By definition of $\mu$, $\mathbb{E}[TY \mid X] = \pi(X)\mu(1,X)$ and
$\mathbb{E}[T \mid X] = \pi(X)$, so:

$$
\mathbb{E}[T\,(Y - \mu(1,X)) \mid X]
= \pi(X)\mu(1,X) - \mu(1,X)\,\pi(X) = 0
$$

and the first term vanishes. By the identical argument applied to $T=0$, using
$\mathbb{E}[(1-T)Y \mid X] = (1-\pi(X))\,\mu(0,X)$ and
$\mathbb{E}[1-T \mid X] = 1-\pi(X)$:

$$
\mathbb{E}[(1-T)(Y - \mu(0,X)) \mid X]
= (1-\pi(X))\,\mu(0,X) - \mu(0,X)\,(1-\pi(X)) = 0
$$

and the second term also vanishes:

$$
\partial_\pi\,\mathbb{E}[\psi][\delta_\pi] = 0.
$$

**Conclusion.**

Since both partial derivatives vanish at the truth for all directions
$\delta_\mu$ and $\delta_\pi$, the AIPW score is Neyman orthogonal. Consequently,
the bias of $\hat{\tau} = \frac{1}{n}\sum_{i=1}^{n}\hat{\psi}^{(i)}$ is second-order in the
nuisance errors,

$$
|\operatorname{Bias}(\hat{\tau})|
\lesssim \lVert \hat{\mu} - \mu \rVert_2\,\lVert \hat{\pi} - \pi \rVert_2,
$$

and therefore vanishes whenever either $\hat{\mu} \rightarrow \mu$ or
$\hat{\pi} \rightarrow \pi$ in probability, which is the double robustness stated in
Step 4 of {prf:ref}`alg-aipw`.
```


```{prf:algorithm} Targeted Maximum Likelihood Estimation (TMLE)
:label: alg-tmle
:class: dropdown

**Inputs** Data $D = \{X, T, Y\}$, ML learners $\mathcal{L}_Y$ (outcome), $\mathcal{L}_T$ (treatment)

**Outputs** Doubly robust ATE estimate $\hat{\tau}$

1. Fit initial outcome model $\hat{\mu}^0(t, x) = \mathcal{L}_Y(Y \sim T, X)$ and propensity $\hat{\pi}(x) = \mathcal{L}_T(T \sim X)$
2. Compute the *clever covariate* $H^{(i)} = \frac{T^{(i)}}{\hat{\pi}(x^{(i)})} - \frac{1 - T^{(i)}}{1 - \hat{\pi}(x^{(i)})}$
3. **Targeting step:** fit a one-parameter *logistic* fluctuation $\hat{\varepsilon}$ by regressing $Y$ on $H$ with offset $\text{logit}\,\hat{\mu}^0$, giving the updated model $\hat{\mu}^\star(t, x)$ *(valid for $Y \in [0,1]$; see the note below for continuous outcomes)*
4. Plug the targeted model into G-computation: $\hat{\tau} = \frac{1}{n}\sum_{i=1}^{n}\left[\hat{\mu}^\star(1, x^{(i)}) - \hat{\mu}^\star(0, x^{(i)})\right]$
5. Return estimated treatment effect $\hat{\tau}$
```


```{note}
:class: dropdown

**Outcome type matters - read before applying TMLE to loss data.** The targeting step above uses a **logistic fluctuation** (offset $\text{logit}\,\hat{\mu}^0$, clever covariate $H$), which operates on outcomes in $[0,1]$. Applying it *directly* to an unbounded loss amount is incorrect - but the fix is **not** to abandon the logistic fluctuation. The recommended default ([Gruber & van der Laan, 2010](https://doi.org/10.2202/1557-4679.1260)) is to **rescale the outcome to $[0,1]$** via $\tilde{Y} = (Y - a)/(b - a)$, run the logistic fluctuation on $\tilde{Y}$, and back-transform; this keeps the targeted predictions in range and is more stable than an identity-link update, which can produce out-of-range fitted values.

In non-life actuarial work bounded outcomes are not the default: the primary outcomes - **claim amounts, loss ratios, and claim counts** - are continuous or count-valued. Two routes:

- **Default - rescale and keep the logistic fluctuation** (any outcome with known or estimable bounds $[a, b]$, including loss ratios in $[0,1]$): map to $[0,1]$, target, and back-transform ([Gruber & van der Laan, 2010](https://doi.org/10.2202/1557-4679.1260)).
- **Alternative - identity-link (Gaussian) fluctuation** ([van der Laan & Rubin, 2006](https://doi.org/10.2202/1557-4679.1043)): valid for unbounded continuous outcomes, but can yield out-of-range predictions and is typically less stable.

A caveat specific to insurance: heavy-tailed claim **severities** make *any* fluctuation step fragile, because a handful of large losses dominate the targeting update. A log- or otherwise variance-stabilising transform (taking care over the back-transform bias) is often advisable before TMLE.

In practice, prefer a maintained implementation such as the R package [`tmle`](https://CRAN.R-project.org/package=tmle), which selects the correct fluctuation family for binary, bounded-continuous, and continuous outcomes automatically.
```



## Double Machine Learning (DML)

The DML estimator of [Chernozhukov et al. (2018)](https://doi.org/10.1111/ectj.12097) makes the doubly robust idea robust to flexible, slowly-converging machine-learning nuisance models. For a binary or continuous treatment it builds on the *partially linear model* (PLM) $Y = \tau T + g(X) + \varepsilon$, whose residualize-then-regress solution is Robinson's estimator [(Robinson, 1988)](https://doi.org/10.2307/1912705). By *partialling out* the covariate effect from both $Y$ and $T$ before estimating $\tau$, the resulting moment condition is Neyman-orthogonal, so first-stage estimation error has only a second-order effect on $\hat{\tau}$.

```{prf:algorithm} Double Machine Learning
:label: alg-dml
:class: dropdown

**Inputs** Data $D = \{X, T, Y\}$, ML learners $\mathcal{L}_Y$ (for outcome), $\mathcal{L}_T$ (for treatment)

**Outputs** Estimated causal effect $\hat{\tau}$

1. Split data $D$ into two disjoint folds $D_A$ and $D_B$ *(Sample splitting)*

2. **Outcome Residualization**
	1. Train model $\hat{m}(X) = \mathcal{L}_Y(Y \sim X)$ on $D_A$ *(Predict $Y$ using covariates only)*
	2. Compute residuals $\tilde{Y} = Y - \hat{m}(X)$ on $D_B$

3. **Treatment Residualization**
	1. Train model $\hat{\pi}(X) = \mathcal{L}_T(T \sim X)$ on $D_A$ *(Estimate the treatment conditional mean $\pi(X) = \mathbb{E}[T \mid X]$; for binary $T$ this coincides with the propensity score $\mathbb{P}(T=1 \mid X)$)*
	2. Compute residuals $\tilde{T} = T - \hat{\pi}(X)$ on $D_B$

4. **Causal Estimation**
	1. Estimate $\hat{\tau}$ by **no-intercept OLS** of the outcome residuals on the treatment residuals: $\tilde{Y} = \tau \tilde{T} + \varepsilon$
	2. *Note:* This identifies the effect using only the "exogenous" variation in $T$

5. **Cross-fitting:** swap the roles of $D_A$ and $D_B$ (fit the nuisances on $D_B$, then residualise and estimate on $D_A$) and **average** the two $\hat{\tau}$ estimates. With $K$ folds, repeat for each held-out fold and average, so every observation contributes to estimation while its nuisances are always fit out-of-fold - recovering full efficiency.

6. Return estimated treatment effect $\hat{\tau}$
```

```{note}
**What the partially linear model actually targets.** The PLM $Y = \tau T + g(X) + \varepsilon$ treats $\tau$ as a *single constant* - an implicit homogeneous-effects assumption. When the true effect is heterogeneous, $\tau(X)$, Robinson's residual-on-residual regression does *not* return the standard ATE $= \mathbb{E}[\tau(X)]$ but the **propensity-overlap-weighted** average

$$
\tau^* = \frac{\mathbb{E}\!\big[\tau(X)\,\pi(X)\,(1-\pi(X))\big]}{\mathbb{E}\!\big[\pi(X)\,(1-\pi(X))\big]},
$$

with $\pi(X) = \mathbb{E}[T \mid X]$ the propensity score, which over-weights the region of good overlap ($\pi \approx \tfrac12$) and under-weights the propensity tails. $\tau^*$ equals the ATE only when effects are homogeneous or $\pi(X)$ is constant (an RCT) - neither holds in confounded insurance data. To target $\mathbb{E}[\tau(X)]$ under heterogeneity, use the **interactive model** $Y = \tau(X)T + g(X) + \varepsilon$ with an AIPW/doubly robust score, or average the CATEs from the meta-learners and causal forests in {doc}`heterogeneous_effects` (the partially linear vs. interactive regression models of [Chernozhukov et al., 2018](https://doi.org/10.1111/ectj.12097)). Mixing a PLM-DML "ATE" with averaged causal-forest CATEs can therefore yield inconsistent numbers.
```
