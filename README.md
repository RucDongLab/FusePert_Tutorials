# FusePert tutorials

Worked notebooks for predicting perturbation responses and interpreting gene networks with FusePert.

**Code availability.** The FusePert source code will be released publicly after the paper is published. The tutorial notebooks, including their example code and saved outputs, are available now.

**Start with [installation and data setup](source/installation.md), then work through K562: [prepare expression data](source/tutorials/single_perturbation/K562/01_preprocess.ipynb) → [build biological priors](source/tutorials/single_perturbation/K562/02_build_priors.ipynb) → [train and evaluate](source/tutorials/single_perturbation/K562/03_train_and_evaluate.ipynb).**

## Tutorial collection

| Task | Saved runs included |
|---|---|
| [Single-gene prediction](source/tutorials/single_perturbation) | K562, Adamson2016, H1 (AIVC2025), Jurkat, RPE1 and HepG2. Each has all three stages. |
| [Cross-context prediction](source/tutorials/cross_context) | Complete held-out K562 workflow. Jurkat, RPE1 and HepG2 include stages 01–02. |
| [Norman gene pairs](source/tutorials/double_perturbation/Norman) | Complete combination-holdout and gene-holdout workflows. |
| [K562 network analysis](source/tutorials/single_perturbation/K562) | Attention margins, network benchmarks and clustering, group–module associations and Jurkat-to-K562 prior transfer. |

The collection contains 37 notebooks with recorded execution counts and saved outputs. Of these, 33 report FusePert 1.1.0 and four do not report a version. FusePert software, installers and standalone analysis scripts are excluded from this tutorial collection. The K562 clustering example gives 41 groups and 32 modules for its checkpoint. Dataset files and large prior inputs are linked in the notebooks. Notebook code and analytical outputs are retained; local machine paths in saved text are anonymized.
