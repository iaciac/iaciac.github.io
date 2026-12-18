---
title: From visits to preferences in plant–pollinator networks
subtitle: Separating genuine preferences from abundance in plant–pollinator networks
date: 2026-09-24
tags: ["Ecological networks"]
image:
  focal_point: 'top'
---

New preprint! What can visit counts tell us about the preferences between plants and pollinators?

<!--more-->

Great work from [Leonardo Federici](https://www.networkscienceinstitute.org/people/leonardo-federici), together with [Eleni Matechou](https://www.seresearch.qmul.ac.uk/cpsd/people/eatechou/): the first preprint from Leonardo's PhD project at the [Network Science Institute](https://www.networkscienceinstitute.org/) is online!

**"Inferring the latent network of pairwise mutualistic preferences from observed plant–pollinator interactions"** ----> [[link to bioRxiv](https://www.biorxiv.org/content/10.64898/2026.09.17.751682v1)]

---
---

A lot of ecology runs on **networks of who interacts with whom** ([Bascompte et al., 2003](https://doi.org/10.1073/pnas.1633576100); [Delmas et al., 2019](https://doi.org/10.1111/brv.12433)). Behind every interaction, however, there is a latent ecological process: pollinators have **preferences** for some plants over others, species differ in how **abundant** they are, and environmental conditions change across sites and seasons.


For plants and pollinators, networks are usually built from **field visits**: each time a pollinator is observed on a flower, a count goes up, and **counts become edge weights** of a bipartite network ---or are collapsed into a simple presence/absence of interactions.

{{< figure src="fig2.jpg" width=760 >}}

**Counting visits is not enough**

A high count, however, does not mean that two species **prefer** each other. It can simply mean that one of them is very **abundant**, or that a site was **sampled a lot** ([Vázquez et al., 2009](https://doi.org/10.1093/aob/mcp057); [Staniczenko et al., 2013](https://doi.org/10.1038/ncomms2422); [Jordano, 2016](https://doi.org/10.1111/1365-2435.12763)). In our simulations, the same underlying preferences produce very different observed networks depending on species abundances and sampling effort.

{{< figure src="fig3.jpg" width=760 >}}

The problem gets worse when data collected across several **sites or time points** get aggregated into a single network, as interactions are known to vary in space and time ([Poisot et al., 2015](https://doi.org/10.1111/oik.01719); [CaraDonna et al., 2021](https://doi.org/10.1111/ele.13623)). Preference, abundance, activity, sampling effort, and local conditions all get **conflated into one number**.

**Separating preference from everything else**

We built a **hierarchical Bayesian model** that separates genuine preference from these confounding effects, inferring the **latent network of pairwise mutualistic preferences** from the same visit data that are already widely collected. The model handles data replicated across sites and time points, and it propagates uncertainty all the way to any network measure computed on top of it ---extending previous efforts to [reconstruct plant–pollinator networks from observational data](https://doi.org/10.1038/s41467-021-24149-x).

{{< figure src="fig-model.jpg" width=760 >}}

When the same community is observed at several sites, the model recovers the underlying preferences, while simply **aggregating the observed counts** mixes them up with species abundances.

{{< figure src="fig4.jpg" width=760 >}}

**What changes**

Applied to empirical communities, the model **changes which pairs look like strong partnerships**, surfacing real preferences that were hidden under low visit counts.

{{< figure src="fig5.jpg" width=760 >}}

We also applied it to a dataset collected along an **urbanisation gradient** ([Fisogni et al., 2022](https://doi.org/10.1016/j.landurbplan.2022.104512)), a key driver of change for pollinators ([Harrison & Winfree, 2015](https://doi.org/10.1111/1365-2435.12486); [Liang et al., 2023](https://doi.org/10.1111/ele.14277)). We found that a lot of what looked like pollinators **switching partners** was actually just a change in the **abundance** of their usual partners, not a change in **preference**.

{{< figure src="fig6.jpg" width=760 >}}

Because it acts on the very first step of network construction, the framework has broad implications, placing network-based approaches to plant–pollinator communities on firmer ground.

---

Read the full preprint on [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.09.17.751682v1).
