---
title: "Modeling the Spread of Misfolded Proteins in Alzheimer’s Disease using Higher-Order Simplicial Complex Contagion"
authors: ["M. Wardynski", admin, "G. Petri", "V. Latora", "A. Crimi"]
date: "2025-12-03"
doi: "10.1109/EMBC58623.2025.11253716"

# Schedule page publish date (NOT publication's date).
publishDate: "2025-12-03"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["paper-conference"]

# Publication name and optional abbreviated publication name.
publication: "*2025 47th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)*"
publication_short: ""

abstract: "Neurodegenerative diseases are characterized by complex proteins misfolded that propagate within the brain. For instance, current findings highlight the role of 2 specific misfolded proteins in Alzheimer which are believed to spread using brain fibers as highways. Previous studies investigated such spreading by simulation models or machine learning-based predictors which adopt the brain connectome as the underlying spreading network. However, the structural connectome by construction only describes pairwise connections between nodes in a graph. High-order interaction complex networks offer significant advantages over normal graphs because they can capture interactions that go beyond simple pairwise relationships. Protein misfolding and aggregation often involve cooperative behaviors or group dynamics that normal graphs, with their focus on individual edges, cannot adequately represent. The non-linear and multiscale nature of protein misfolding might be better suited to a richer representation of higher-order models. In this study we investigate whether higher-order networks can provide improved fits and explanatory power in this context. More specifically, we employ a simplicial complex contagion model for amyloid beta to predict protein misfolding spread. The simplicial contagion complex produced a mean reconstruction error of 0.030 for Alzheimer’s patients regarding the predicted protein deposition across all brain regions in a 2-year horizon and other results, outperforming previous studies, especially for cases in which the misfolded proteins were non-increasing steadily. Despite the limited time span, this study highlights the potential of combining advanced network analysis to capture the intricate dynamics of protein aggregation across neural networks.Clinical relevance— This study highlights the potential of high-order networks to improve predictions of misfolded protein spread in Alzheimer’s, offering better insight into protein aggregation dynamics."

# Summary. An optional shortened abstract.
summary: ""

tags: ["Higher-order", "Spreading", "Protein misfolding", "Alzheimer", "Contagion and tipping points"]
featured: false

# links:
# - name: ""
#   url: ""
url_pdf: "https://doi.org/10.1109/EMBC58623.2025.11253716"
url_code: "https://github.com/mwardynski/MP-spreading-prediction-with-SCM"
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
image:
  caption: ''
  focal_point: ""
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: [example]
---
