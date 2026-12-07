# Fairness and Causal Inference

Beyond causal bias, actuaries face a distinct but related challenge: ensuring that models do not discriminate against protected groups. EU regulation prohibits the use of protected characteristics (e.g. gender, ethnicity) for insurance pricing - sex under [Directive 2004/113/EC](https://eur-lex.europa.eu/eli/dir/2004/113/oj) (as interpreted in the *Test-Achats* ruling) and ethnicity under [Directive 2000/43/EC](https://eur-lex.europa.eu/eli/dir/2000/43/oj) - but simply dropping the sensitive attribute $S$ does not solve the problem.

### When is risk classification *discrimination*?

A premium is a price for expected risk. Charging a 70-year-old more than a 30-year-old for life cover is differentiation that virtually everyone accepts, because age is a genuine, causal driver of mortality. Charging a woman more than an otherwise-identical man for the *same* cover - purely because of her sex - is differentiation that most legal systems now **prohibit**. The difference is not statistical strength (sex can be a very strong predictor); it is a societal judgement that some characteristics must not be priced on, even when they are predictive.

This judgement is encoded in regulation:

- **EU - sex.** The Gender Directive ([2004/113/EC](https://eur-lex.europa.eu/eli/dir/2004/113/oj)), as interpreted by the Court of Justice in the *Test-Achats* ruling ([C-236/09](https://curia.europa.eu/juris/liste.jsf?num=C-236/09), effective 21 December 2012), requires **unisex pricing**: sex may not be used as a rating factor that produces differences in individual premiums or benefits.
- **EU - AI systems.** Under the EU AI Act ([Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)), AI systems used for **risk assessment and pricing in life and health insurance** are classified as *high-risk*, triggering obligations on data governance, transparency and bias monitoring.
- **Switzerland.** Switzerland is outside the EU, and sex-differentiated tariffs have historically been permitted in private insurance; supervision focuses on actuarial justification and the revised [Federal Act on Data Protection](https://www.fedlex.admin.ch/eli/cc/2022/491/en) (nFADP, in force 2023). The direction of travel - scrutiny of proxy discrimination in algorithmic pricing - nonetheless mirrors the EU debate.

```{warning}
Regulation in this area moves quickly and differs by line of business and jurisdiction. The specifics above are orientation, not legal advice - **verify the current rules** for your market and product before relying on them.
```

The actuarial problem this creates is precise: we must build a price that is **predictive of risk** yet **free of (direct and indirect) dependence on the protected attribute** $S$. Deleting $S$ is necessary but, as we now show, far from sufficient.

### Proxy Discrimination

```{prf:definition} Proxy Discrimination
:label: proxy-discrimination-def
:class: dropdown

**Proxy discrimination** (indirect discrimination) occurs when non-protected covariates $X$ that are correlated with the sensitive attribute $S$ allow the model to implicitly reconstruct $S$, even though $S$ is not used as an input.
```

The mechanism is the tower property of conditional expectation: $\mu(X) = \int \mu(X, s) \, \mathrm{d}\mathbb{P}(S{=}s \mid X)$. If $X$ and $S$ are dependent, the unawareness price channels information about $S$ through $X$ ([Lindholm et al., 2022](https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/discriminationfree-insurance-pricing/ED25C4053690E56050F437B8DF2AD117)).

Causally, this is cleanest to see on a graph. {numref}`fig-fairness-dag` separates the covariates into a **proxy** $X_1$ that is influenced by the sensitive attribute ($S \to X_1$) and a **legitimate risk factor** $X_2$ that is not. The dependence of the price on $S$ then decomposes into **path-specific effects**: a *direct* effect $S \to Y$ (overt discrimination, blocked by not using $S$) and an *indirect* effect along $S \to X_1 \to Y$ (proxy discrimination, which survives unawareness). The legitimate channel $X_2 \to Y$ is exactly what we want the price to retain. Framing fairness this way - which pathways may transmit $S$'s influence to the price - is what ties the rest of this chapter to the causal machinery of {doc}`graphical_models` and {doc}`diagnostics_debiasing`: the discrimination-free price below is the estimand that keeps the $X_2 \to Y$ path while cutting the $S \to X_1 \to Y$ path.

```{figure} figs/fairness_dag.svg
:width: 80%
:name: fig-fairness-dag

Proxy discrimination as a path-specific effect. The sensitive attribute $S$ reaches the claim $Y$ through two routes: the **proxy path** $S \to X_1 \to Y$ (indirect discrimination, which persists even when $S$ is dropped as an input) and, in general, a direct path $S \to Y$. The **legitimate risk factor** $X_2$ affects $Y$ without carrying any information about $S$. Discrimination-free pricing aims to retain the $X_2 \to Y$ channel while severing $S$'s influence through $X_1$.
```

### From Unawareness to the Discrimination-Free Price

```{prf:definition} Fairness through Unawareness
:label: fairness-unawareness
:class: dropdown

A model satisfies **fairness through unawareness** if it does not use the sensitive attribute $S$ as input: $\hat{\mu}(X) = f(X)$.
```

Unawareness is not sufficient - it does not prevent proxy discrimination.

```{prf:definition} Discrimination-Free Pricing
:label: discrimination-free-pricing
:class: dropdown

The **discrimination-free price** ([Lindholm et al., 2022](https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/discriminationfree-insurance-pricing/ED25C4053690E56050F437B8DF2AD117)) averages the best-estimate price over the *marginal* population distribution of the sensitive attribute, severing its link with the covariates:

$$
\mu^{\mathrm{df}}(x) = \int \mu(x, s) \, \mathrm{d}\mathbb{P}(s), \qquad \mu(x, s) = \mathbb{E}[Y \mid X = x, S = s].
$$

Because $S$ is integrated against its marginal $\mathbb{P}(s)$ rather than its conditional $\mathbb{P}(s \mid x)$, the resulting price removes both the direct and the proxy (indirect) dependence on $S$ while remaining a genuine function of the risk covariates $X$.
```

```{prf:remark} When unawareness is already discrimination-free
:label: unawareness-sufficient
:class: dropdown

If the outcome does not depend on $S$ given $X$ - that is,

$$
\mathbb{P}(Y \leq y \mid X, S) = \mathbb{P}(Y \leq y \mid X) \quad \text{for all } y
$$

- then $\mu(x, s)$ does not vary with $s$, and the discrimination-free price {prf:ref}`discrimination-free-pricing` coincides with the plain best-estimate (unawareness) price $\mu(x)$. This condition is a property of the *data-generating process*, not a definition of fairness: when it fails, $\mu^{\mathrm{df}}$ still removes the dependence on $S$, whereas the unawareness price channels it through $X$.
```

```{prf:remark} Limits of counterfactual fairness for immutable attributes
:label: counterfactual-limits
:class: dropdown

The machine learning literature proposes **counterfactual fairness** ([Kusner et al., 2017](https://arxiv.org/abs/1703.06856)): a predictor is fair if its output would be unchanged had the individual's sensitive attribute been different, with every $S$-descendant regenerated accordingly. Formally ([Kusner et al., 2017](https://arxiv.org/abs/1703.06856), Def. 3) this requires the counterfactual prediction $\hat{\mu}_{S \leftarrow s'}(U)$ - a function of the latent background variables $U$ (the abduction–action–prediction recipe), *not* of the factual features $X$: under the intervention $do(S = s')$ any covariate that descends from $S$ is recomputed from the structural equations rather than held at its observed value.

For immutable characteristics such as gender or ethnicity, this counterfactual is philosophically ill-defined. Because $X$ is partly *constituted* by $S$ through the very causal pathways we are trying to reason about, there is no coherent notion of what the individual's covariates would look like had they been born into a different group. Enforcing counterfactual fairness may therefore erase legitimate causal effects and requires strong, untestable assumptions about the structural equations - assumptions that cannot be verified from observational data alone.
```

```{prf:remark} Causal interpretation of the discrimination-free price
:label: causal-dfp-connection
:class: dropdown

[Lindholm et al. (2022)](https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/discriminationfree-insurance-pricing/ED25C4053690E56050F437B8DF2AD117), Section 3, provide a causal motivation for {prf:ref}`discrimination-free-pricing` that sidesteps the difficulties of counterfactual fairness entirely. The starting point is a **directed acyclic graph (DAG)** in which $S$ may influence $Y$ both directly ($S \to Y$) and indirectly by shaping the non-protected covariates ($S \to X \to Y$).

The causal question posed is:

> *Given that a policyholder has non-protected characteristics $X = x$, what is the expected claim after removing all causal influence - direct and indirect - of $S$ on $Y$?*

Crucially, the intervention used to answer this question is **not** $do(S = s')$ (changing the sensitive attribute), but rather $do(X = x)$ - **fixing the non-protected covariates to their observed value externally**. This cuts the causal edge $S \to X$ in the DAG: in the resulting mutilated graph, $X$ is no longer influenced by $S$, so $S$ and $X$ become statistically independent. The sensitive attribute $S$ remains free to vary according to its population marginal $\mathbb{P}(S)$.

Applying the **truncated factorisation formula** to the mutilated graph then yields ([Proposition 15 of Lindholm et al.](https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/discriminationfree-insurance-pricing/ED25C4053690E56050F437B8DF2AD117)):

$$E\bigl[Y \mid do(X{=}x)\bigr] = \int E[Y \mid X{=}x,\, S{=}s] \, \mathrm{d}\mathbb{P}(S{=}s) = \mu^{\mathrm{df}}(x),$$

which is precisely the discrimination-free price. Causally, $\mu^{\mathrm{df}}$ is the expected claim *in the world where observing $X = x$ conveys no information about $S$* - because $X$ was set by external intervention rather than generated by $S$.

This resolves the philosophical objection cleanly: **we never intervene on $S$ at all**. No assumptions about "what $X$ would look like under a different gender" are needed. The intervention is on the quantity we condition on ($X$), not on the protected attribute. Lindholm et al. also note that the Markovian DAG assumptions underlying Proposition 15, while reasonable in many insurance contexts, are *not* a prerequisite: the discrimination-free price formula removes indirect discrimination regardless of whether a full causal model is available.
```

### Group Fairness Criteria as Diagnostic Checks

```{prf:remark} Group Fairness Criteria
:label: group-fairness-criteria
:class: dropdown

The machine learning literature evaluates a predictor against several **group fairness criteria** ([Barocas et al., 2019](https://fairmlbook.org/)). The interactive explainer below lets you toggle between the criteria defined in this section and watch the consequence of each choice. Most are *classification-parity* conditions that constrain the decision $\hat{Y}$ (its rate or its errors) across groups; calibration is different - it constrains the outcome given the score, $Y \perp\!\!\!\perp S \mid \hat{\mu}(X)$, fixing the statistical meaning of the score rather than the decision rate. What distinguishes the criteria is *which* errors they equalise, and therefore *what they cost* when the groups have genuinely different risk.
```

```{raw} html
<iframe id="fairprice" src="../figure/fairness_price_explainer.html?v=20260612d"
        style="width:100%; border:none; height:900px;"
        title="Discrimination-free pricing interactive explainer"></iframe>
<script>
(function () {
  var iframe = document.getElementById('fairprice');
  function currentTheme() {
    var root = document.documentElement;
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
    if (e.data.type === 'fair-price-height') {
      iframe.style.height = (e.data.height + 20) + 'px';
    } else if (e.data.type === 'fair-price-ready') {
      sendTheme();
    }
  });
  new MutationObserver(sendTheme).observe(document.documentElement, {
    attributes: true, attributeFilter: ['data-mode', 'data-theme']
  });
  window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', sendTheme);
  iframe.addEventListener('load', sendTheme);
  sendTheme();
})();
</script>
```

The **weakest** criterion is {prf:ref}`fairness-unawareness` (group unawareness): $S$ is simply not an input. As the whole of this page argues, proxy discrimination defeats it. The four criteria below are progressively more demanding constraints on the *decisions*, not the inputs.

```{prf:definition} Demographic (Statistical) Parity
:label: demographic-parity
:class: dropdown

A decision satisfies **demographic parity** if the flag is independent of the protected attribute,

$$
\hat{Y} \perp\!\!\!\perp S \quad\Longleftrightarrow\quad \mathbb{P}(\hat{Y}{=}1 \mid S{=}s) \text{ is equal for all } s,
$$

i.e. each group is flagged at the same rate ([Dwork et al., 2012](https://arxiv.org/abs/1104.3913)).

**Interpretation** Parity is enforced *regardless of true risk*. When base rates genuinely differ, equalising selection rates means either lowering the bar for the lower-risk group or raising it for the higher-risk group - so qualified individuals are passed over in one group and unqualified ones flagged in the other. It maximally protects against disparate impact but is the most costly in accuracy and induces explicit cross-subsidy between groups.
```

```{prf:definition} Equal Opportunity & Equalised Odds
:label: equal-opportunity
:class: dropdown

A decision satisfies **equal opportunity** if the true-positive rate is equal across groups,

$$
\hat{Y} \perp\!\!\!\perp S \mid Y{=}1 \quad\Longleftrightarrow\quad \mathbb{P}(\hat{Y}{=}1 \mid Y{=}1, S{=}s) \text{ is equal for all } s,
$$

so genuinely high-cost risks are caught at the same rate in every group ([Hardt et al., 2016](https://arxiv.org/abs/1610.02413)). Requiring equality of *both* the true- and false-positive rates is the stronger **equalised odds** criterion.

**Interpretation** Equal opportunity controls only the *miss* rate: it guarantees no group is systematically under-served among the truly high-risk, but says nothing about false positives, so one group may still bear more unwarranted reviews. Equalised odds closes that gap, but is so restrictive that - except in degenerate cases - it cannot hold together with calibration when base rates differ, and may force the model to *discard* predictive information to balance the error rates.
```

```{prf:definition} Equal Accuracy
:label: equal-accuracy
:class: dropdown

A decision satisfies **equal accuracy** (overall accuracy equality) if it is correct equally often in each group,

$$
\mathbb{P}(\hat{Y}{=}Y \mid S{=}s) \text{ is equal for all } s
$$

([Berk et al., 2021](https://doi.org/10.1177/0049124118782533)).

**Interpretation** Equal accuracy treats a false positive and a false negative as interchangeable, so two groups can have identical accuracy while one suffers mostly missed high-risk cases and the other mostly false alarms. It is easy to communicate but blind to *which kind* of error each group bears - usually the distinction that matters most for fairness.
```

```{prf:definition} Predictive Parity (Calibration)
:label: predictive-parity
:class: dropdown

A score satisfies **predictive parity / calibration** if its meaning does not depend on the group,

$$
Y \perp\!\!\!\perp S \mid \hat{\mu}(X),
$$

i.e. among everyone assigned the same price $\hat{\mu}(X)$, the realised risk is the same regardless of group ([Chouldechova, 2017](https://doi.org/10.1089/big.2016.0047)).

**Interpretation** Calibration is what actuarial soundness and most regulators implicitly demand: a given premium must correspond to the same expected cost for everyone. The price of insisting on it is that, at unequal base rates, a calibrated score *cannot* also equalise true- and false-positive rates - so a calibrated, actuarially fair price will necessarily show group differences in error rates ([Kleinberg et al., 2017](https://arxiv.org/abs/1609.05807)).
```

```{prf:remark} The criteria are mutually incompatible
:label: fairness-incompatibility
:class: dropdown

These criteria are useful **diagnostic checks** but cannot replace causal reasoning. [Lindholm et al. (2022)](https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/discriminationfree-insurance-pricing/ED25C4053690E56050F437B8DF2AD117) show that even a genuinely discrimination-free model violates most of them whenever $X$ and $S$ are statistically dependent. Moreover, except in trivial cases, the criteria are mutually incompatible at unequal base rates: no decision can be simultaneously calibrated *and* equalise both error rates ([Kleinberg et al., 2017](https://arxiv.org/abs/1609.05807); [Chouldechova, 2017](https://doi.org/10.1089/big.2016.0047)). Choosing a criterion is therefore a value judgement about *which* fairness to buy and *which* to forgo - not a technical detail the model can settle on its own.
```


### Actuarial takeaway: fairness is a causal question

Fairness in insurance is, at its core, a question about *which* risk factors society permits actuaries to price on - not a purely statistical question about model inputs. The law draws a bright line at protected attributes such as sex or ethnicity, but the harder cases lie in the middle: **modifiable risk factors**.

A modifiable risk factor is one that an individual can, in principle, change - smoking status, diet, physical activity, driving behaviour recorded by a telematics device. Society generally accepts that these may lead to premium differences, for two reasons: first, the policyholder retains agency over the factor; second, the premium difference creates a direct incentive to reduce the underlying risk, which is socially desirable. This is in sharp contrast to immutable characteristics such as sex or ethnicity, where a premium difference cannot motivate any change in behaviour and serves only to redistribute the cost of risk along lines society has declared off-limits.

The distinction matters for proxy discrimination. A covariate that is correlated with a protected attribute is not automatically illegitimate: if it is modifiable and genuinely causal, pricing on it may be defensible even if it partially reflects group membership. The difficult cases - occupation, postcode, lifestyle flags - sit between these poles, and resolving them requires an explicit judgement about modifiability, causality, and the societal purpose of the premium signal. Fairness through unawareness cannot make this judgement; the group-fairness criteria cannot make it either, because they are mutually incompatible at unequal base rates. What is needed is a principled framework for distinguishing permissible from impermissible risk differentiation - and that is ultimately a normative question that actuaries, regulators and society must answer together.

