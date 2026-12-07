# Identification Strategies

The previous sections established *when* a causal effect can be recovered from observational data: the core assumptions ({doc}`assumptions`) and the graphical criteria for selecting a valid adjustment set ({doc}`graphical_models`). The central question in observational causal inference is: *which variables should we condition on to identify the causal effect of $T$ on $Y$?* 

This section organises the main **identification strategies** - the structural arguments that re-express a causal estimand purely in terms of the observed data distribution, *before* any particular estimator is chosen. 

Each strategy trades on a different identifying assumption. The choice is dictated by the causal structure encoded in the DAG: which variables are observed, where the confounding enters, and whether a suitable instrument or mediator is available.

## Strategies at a Glance

| Strategy | Identifying assumption | Handles | Estimation (see {doc}`inference`) |
|---|---|---|---|
| **Back-door adjustment** | All confounders of $(T, Y)$ are observed | Measured confounding | {doc}`direct_adjustment` |
| **Front-door adjustment** | An observed mediator intercepts all $T \rightarrow Y$ paths | Unmeasured confounding of $(T, Y)$ | Plug-in via the two-stage formula in {prf:ref}`frontdoor-criterion`; no dedicated estimator in {doc}`inference` (see Pearl, 2009, §3.3.2) |
| **Instrumental variables** | An instrument affects $Y$ only through $T$ | Unmeasured confounding | {doc}`instrumental_variables` |

## Back-door Adjustment

When the observed covariates $X$ satisfy the Backdoor Criterion ({prf:ref}`backdoor-criterion`), the causal effect is identified by the adjustment formula

$$
\mathbb{P}(Y \le y \mid \text{do}(T=t)) = \sum_{x} \mathbb{P}(Y \le y \mid T=t, X=x)\, \mathbb{P}(X=x).
$$

Writing the adjustment formula for the cumulative distribution function at a threshold $y$ makes clear that it identifies the distribution of $Y$, not only its mean, and remains well-defined for continuous outcomes. This is the workhorse identification strategy and underpins propensity-score and regression-based estimators in {doc}`inference`.

The back-door criterion below gives the graphical test for when a candidate adjustment set $Z$ closes all back-door paths ([Shalizi, 2025, Ch. 20](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/ADAfaEPoV.pdf)).

### The Backdoor Criterion

```{prf:criterion} Backdoor Criterion
:class: dropdown
:label: backdoor-criterion

A set of variables $Z$ satisfies the **backdoor criterion** relative to the ordered pair $(T, Y)$ in a DAG $\mathcal{G}$ if:

1. No node in $Z$ is a **descendant** of $T$, and
2. $Z$ **blocks every path** between $T$ and $Y$ that contains an arrow *into* $T$ (i.e. every "backdoor path").

If $Z$ satisfies the backdoor criterion, then the causal effect of $T$ on $Y$ is identifiable and given by the **adjustment formula**:

$$
\mathbb{P}(Y \le y \mid \text{do}(T=t)) = \sum_{z} \mathbb{P}(Y \le y \mid T=t, Z=z) \, \mathbb{P}(Z=z)
$$
```

The adjustment formula expresses the interventional CDF $\mathbb{P}(Y \le y \mid \text{do}(T=t))$ in terms of the observed data distribution. This is precisely the bridge between causal and statistical estimands discussed in {prf:ref}`exchangeability` ([Rosenbaum & Rubin, 1983](https://doi.org/10.1093/biomet/70.1.41)).

```{prf:algorithm} Backdoor Criterion Check
:label: backdoor-algorithm
:class: dropdown

**Input:** DAG $\mathcal{G}$, treatment $T$, outcome $Y$, candidate adjustment set $Z$

**Output:** `True` if $Z$ satisfies the backdoor criterion, `False` otherwise

1. **Check descendant condition:** For each $z_i \in Z$:
	1. If $z_i \in \text{Descendants}(T)$ in $\mathcal{G}$, return `False`
2. **Enumerate backdoor paths:** Find all (undirected) paths between $T$ and $Y$ whose first edge points into $T$ (i.e. any path of the form $T \leftarrow \cdots\ Y$); the interior of such a path may itself contain colliders
3. **Check blocking:** For each backdoor path $p$:
	1. If $p$ is not blocked by $Z$ (applying the $d$-separation rules from {prf:ref}`blocked-path`), return `False`
4. Return `True`
```

```{prf:example} Applying the Backdoor Criterion
:label: backdoor-example
:class: dropdown

Consider the DAG:

$F \rightarrow T, \quad F \rightarrow Y, \quad T \rightarrow Y$

- **Candidate $Z = \{F\}$**: $F$ is not a descendant of $T$ ✓. The only backdoor path is $T \leftarrow F \rightarrow Y$, which is blocked by conditioning on $F$ ✓. The backdoor criterion is satisfied.
- **Candidate $Z = \emptyset$**: The backdoor path $T \leftarrow F \rightarrow Y$ is not blocked ✗. The criterion fails.
```

## Front-door Adjustment

When confounding between $T$ and $Y$ is unobserved but an observed mediator $M$ intercepts every directed path from $T$ to $Y$, the Frontdoor Criterion ({prf:ref}`frontdoor-criterion`) identifies the effect through a two-stage decomposition that avoids conditioning on the unobserved confounder.

### The Frontdoor Criterion

When backdoor paths run through **unobserved** confounders and therefore cannot be blocked, the backdoor criterion cannot be applied. The frontdoor criterion provides an alternative identification strategy through an observed mediator ([Shalizi, 2025, Ch. 20](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/ADAfaEPoV.pdf)).

```{prf:criterion} Frontdoor Criterion
:label: frontdoor-criterion
:class: dropdown

A set of variables $M$ satisfies the **frontdoor criterion** relative to $(T, Y)$ in a DAG $\mathcal{G}$ if:

1. $M$ **intercepts all directed paths** from $T$ to $Y$ (i.e. every causal path from $T$ to $Y$ passes through some $m \in M$),
2. There is **no unblocked backdoor path** from $T$ to $M$, and
3. All backdoor paths from $M$ to $Y$ are **blocked by $T$**.

If $M$ satisfies the frontdoor criterion, the causal effect is identified by:

$$
\mathbb{P}(Y \le y \mid \text{do}(T=t)) = \sum_{m} \mathbb{P}(M=m \mid T=t) \sum_{t'} \mathbb{P}(Y \le y \mid T=t', M=m) \, \mathbb{P}(T=t')
$$
```

```{prf:algorithm} Frontdoor Criterion Check
:label: frontdoor-algorithm
:class: dropdown

**Input:** DAG $\mathcal{G}$, treatment $T$, outcome $Y$, candidate mediator set $M$

**Output:** `True` if $M$ satisfies the frontdoor criterion, `False` otherwise

1. **Check path interception:** For each directed path $p$ from $T$ to $Y$:
	1. If $p$ does not pass through any $m_i \in M$, return `False`
2. **Check no backdoor $T \to M$:** For each $m_i \in M$:
	1. If there exists an unblocked backdoor path from $T$ to $m_i$ (not through $Y$), return `False`
3. **Check backdoor $M \to Y$ blocked by $T$:** For each $m_i \in M$:
	1. If there exists a backdoor path from $m_i$ to $Y$ that is not blocked by $\{T\}$, return `False`
4. Return `True`
```

```{prf:example} Frontdoor Criterion with Unobserved Confounding
:label: frontdoor-example
:class: dropdown

Consider the DAG where $U$ is unobserved:

$U \rightarrow T, \quad U \rightarrow Y, \quad T \rightarrow M, \quad M \rightarrow Y$

- The backdoor criterion **fails** because we cannot condition on $U$.
- **Candidate $M = \{M\}$**: All causal paths from $T$ to $Y$ go through $M$ ✓. The only backdoor path from $T$ to $M$, namely $T \leftarrow U \rightarrow Y \leftarrow M$, is **blocked by the unconditioned collider at $Y$** (both $U \rightarrow Y$ and $M \rightarrow Y$ are arrows into $Y$; {prf:ref}`collider`) - it is blocked, not absent ✓. The backdoor path from $M$ to $Y$ through $U$ is $M \leftarrow T \leftarrow U \rightarrow Y$, which is blocked by $T$ ✓. The frontdoor criterion is satisfied.
```

```{figure} figs/frontdoor.svg
:width: 80%
:name: fig-frontdoor

The frontdoor setting: the unobserved confounder $U$ (dashed) blocks the backdoor criterion, but the observed mediator $M$ intercepts all directed paths from $T$ to $Y$, enabling identification.
```



### Comparison of Criteria

| | Backdoor Criterion | Frontdoor Criterion |
|---|---|---|
| **Requires** | Observed confounders | Observed mediator |
| **Blocks** | Non-causal (backdoor) paths | Uses causal path through mediator |
| **Fails when** | Confounders are unobserved | No suitable mediator exists |
| **Adjusts for** | Common causes $F$ | Mediator $M$ via two-step identification |


## Causal Discovery

Given observational data, can we *learn* the DAG rather than assuming it? **Causal discovery** algorithms attempt to infer causal structure from conditional independence relations in the data ([Shalizi, 2025, Ch. 22](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/ADAfaEPoV.pdf)).

### Markov Equivalence

```{prf:definition} Markov Equivalence Class
:label: markov-equivalence
:class: dropdown

Two DAGs are **Markov equivalent** if they encode exactly the same set of $d$-separation (conditional independence) statements ([Verma & Pearl, 1990](https://arxiv.org/abs/1304.1108)). DAGs in the same equivalence class share the same **skeleton** (undirected edges) and the same set of **v-structures** (collider patterns $X \rightarrow C \leftarrow Y$ where $X$ and $Y$ are not adjacent).
```

Observational data alone can only identify the DAG up to its Markov equivalence class. Orienting all edges requires either interventional data or additional assumptions ([Shalizi, 2025, Section 22.3](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/ADAfaEPoV.pdf)).

### The SGS Algorithm

The **SGS algorithm** ([Spirtes, Glymour & Scheines, 1993](https://doi.org/10.1007/978-1-4612-2748-9)) is a constraint-based procedure that recovers the Markov equivalence class from conditional independence tests. The following pseudo-code is adapted from [Shalizi (2025, Section 22.7)](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/ADAfaEPoV.pdf).

```{prf:algorithm} SGS Algorithm
:label: sgs-algorithm
:class: dropdown

**Input:** Set of variables $V$, conditional independence oracle (or statistical test)

**Output:** Partially directed graph (CPDAG) representing the Markov equivalence class

**Phase I - Skeleton Recovery:**

1. Start with the **complete undirected graph** on $V$
2. For each pair of nodes $(X, Y)$ with $X \neq Y$:
	1. For each subset $S \subseteq V \setminus \{X, Y\}$ (in order of increasing size):
		1. Test whether $X \perp\!\!\!\perp Y \mid S$
		2. If independent: **remove** the edge $X - Y$ and record $S$ as the **separating set** $\text{Sep}(X,Y) \leftarrow S$
		3. Break (move to next pair)

**Phase II - Orient V-Structures:**

3. For each **unshielded triple** $(X, Z, Y)$ - where $X - Z$ and $Z - Y$ but $X$ and $Y$ are **not** adjacent:
	1. If $Z \notin \text{Sep}(X, Y)$: orient as $X \rightarrow Z \leftarrow Y$ (v-structure / collider)

**Phase III - Orient Remaining Edges:**

4. Repeatedly apply **Meek's orientation rules** ([Meek, 1995](https://dl.acm.org/doi/10.5555/2074158.2074204)) until no more edges can be oriented:
	1. **R1 - No new v-structures:** If $X \rightarrow Z - Y$ and $X$ and $Y$ are not adjacent, orient as $Z \rightarrow Y$ (orienting $Y \rightarrow Z$ would create a new unshielded collider at $Z$)
	2. **R2 - Acyclicity:** If there is a directed path $X \rightarrow \cdots \rightarrow Y$ and an undirected edge $X - Y$, orient as $X \rightarrow Y$ (orienting $Y \rightarrow X$ would close a directed cycle)
	3. **R3 - No new v-structures:** If $X - Y$, $X - Z$, $X - W$, $Z \rightarrow Y$, $W \rightarrow Y$, and $Z$ and $W$ are not adjacent, orient as $X \rightarrow Y$
	4. **R4 - Acyclicity:** If $X - Y$, $X - Z$, $X - W$, $Z \rightarrow W$, $W \rightarrow Y$, and $Z$ and $Y$ are not adjacent, orient as $X \rightarrow Y$
```

The SGS algorithm is correct under the assumptions of the Causal Markov Condition ({prf:ref}`causal-markov`) and faithfulness ({prf:ref}`faithfulness`). In practice, the **PC algorithm** (a computationally efficient variant) is more commonly used: it restricts the conditioning sets in Phase I to neighbours of $X$ or $Y$ in the current skeleton, greatly reducing the number of tests ([Shalizi, 2025, Section 22.4](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/ADAfaEPoV.pdf)).

```{prf:remark}
:label: discovery-limitations
:class: dropdown

Causal discovery from observational data has fundamental limitations:
- It can only recover the **Markov equivalence class**, not the unique DAG.
- It requires **faithfulness**, which can be violated when causal effects cancel.
- It assumes **no latent confounders** (for the basic SGS/PC algorithms; extensions like FCI handle latent variables).
- Statistical tests for conditional independence have limited power in finite samples, especially with many conditioning variables.
- With continuous conditioning variables, no non-trivial conditional-independence test is uniformly valid over the unrestricted class of absolutely continuous distributions; practical tests therefore require additional assumptions ([Shah & Peters, 2020](https://doi.org/10.1214/19-AOS1857)).
- Treat a learned graph as exploratory: check edge stability across bootstrap resamples and sensitivity to CI-test choice, conditioning-set limits, and background assumptions. Stability is a robustness check, not proof that the graph is correct.
```

**Invariant Causal Prediction (ICP)** offers a complementary approach: rather than learning a full graph from conditional-independence tests, it uses multiple environments to find predictor sets whose relationship with the outcome remains invariant. Under its assumptions, ICP can produce a confidence set for direct causes; it is useful when suitable environments or interventions are available, but it is not a general replacement for SGS/PC ([Peters, Bühlmann & Meinshausen, 2016](https://doi.org/10.1111/rssb.12167)).

## Instrumental Variables

When no admissible adjustment set exists, an **instrument** $I$ - a source of exogenous variation in $T$ that affects $Y$ only through $T$ - can identify a local causal effect. The instrumental-variable estimator and its two-stage least-squares implementation are developed in {doc}`instrumental_variables`.

```{note}
:class: dropdown
This section frames identification only. *How* to estimate each identified quantity from a finite sample - with propensity scores, regression, machine-learning, tree-based, or Bayesian methods - is the subject of {doc}`inference`, and the robustness of the underlying assumptions is examined in {doc}`sensitivity_analysis`.
```
