Data and downloads
==================

Get the full tutorial repository to preserve the directory layout, or download individual files here. Each preprocessing and prior-building page lists additional inputs from their original providers.

Shared data resources
----------------------------

* :download:`cell_barcode_label_mapping.csv <../Data/datasets/Frangieh21/cell_barcode_label_mapping.csv>`
* :download:`knocktf_k562.tsv.gz <../Data/resources/K562_networks/knocktf_k562.tsv.gz>`
* :download:`Jurkat_to_K562_top20.zip <../Data/resources/K562_figures/Jurkat_to_K562_top20.zip>`

Fixed splits
------------

* :download:`cross_context / Frangieh21_IFNg / held_out_context <../Data/splits/cross_context/Frangieh21_IFNg/held_out_context/condition_split.csv>`
* :download:`cross_context / HepG2 / held_out_context <../Data/splits/cross_context/HepG2/held_out_context/condition_split.csv>`
* :download:`cross_context / Jurkat / held_out_context <../Data/splits/cross_context/Jurkat/held_out_context/condition_split.csv>`
* :download:`cross_context / K562 / held_out_context <../Data/splits/cross_context/K562/held_out_context/condition_split.csv>`
* :download:`cross_context / RPE1 / held_out_context <../Data/splits/cross_context/RPE1/held_out_context/condition_split.csv>`
* :download:`double_perturbation / Norman / combination_holdout <../Data/splits/double_perturbation/Norman/combination_holdout/condition_split.csv>`
* :download:`double_perturbation / Norman / gene_holdout <../Data/splits/double_perturbation/Norman/gene_holdout/condition_split.csv>`
* :download:`single_perturbation / AIVC2025 / single_gene <../Data/splits/single_perturbation/AIVC2025/single_gene/condition_split.csv>`
* :download:`single_perturbation / Adamson2016 / single_gene <../Data/splits/single_perturbation/Adamson2016/single_gene/condition_split.csv>`
* :download:`single_perturbation / HepG2 / single_gene <../Data/splits/single_perturbation/HepG2/single_gene/condition_split.csv>`
* :download:`single_perturbation / Jurkat / single_gene <../Data/splits/single_perturbation/Jurkat/single_gene/condition_split.csv>`
* :download:`single_perturbation / K562 / single_gene <../Data/splits/single_perturbation/K562/single_gene/condition_split.csv>`
* :download:`single_perturbation / RPE1 / single_gene <../Data/splits/single_perturbation/RPE1/single_gene/condition_split.csv>`

Notebooks with saved outputs
----------------------------

Single-gene prediction
~~~~~~~~~~~~~~~~~~~~~~

* :download:`AIVC2025 — Prepare expression data <tutorials/single_perturbation/AIVC2025/01_preprocess.ipynb>`
* :download:`AIVC2025 — Build biological priors <tutorials/single_perturbation/AIVC2025/02_build_priors.ipynb>`
* :download:`AIVC2025 — Train and evaluate <tutorials/single_perturbation/AIVC2025/03_train_and_evaluate.ipynb>`
* :download:`Adamson2016 — Prepare expression data <tutorials/single_perturbation/Adamson2016/01_preprocess.ipynb>`
* :download:`Adamson2016 — Build biological priors <tutorials/single_perturbation/Adamson2016/02_build_priors.ipynb>`
* :download:`Adamson2016 — Train and evaluate <tutorials/single_perturbation/Adamson2016/03_train_and_evaluate.ipynb>`
* :download:`HepG2 — Prepare expression data <tutorials/single_perturbation/HepG2/01_preprocess.ipynb>`
* :download:`HepG2 — Build biological priors <tutorials/single_perturbation/HepG2/02_build_priors.ipynb>`
* :download:`HepG2 — Train and evaluate <tutorials/single_perturbation/HepG2/03_train_and_evaluate.ipynb>`
* :download:`Jurkat — Prepare expression data <tutorials/single_perturbation/Jurkat/01_preprocess.ipynb>`
* :download:`Jurkat — Build biological priors <tutorials/single_perturbation/Jurkat/02_build_priors.ipynb>`
* :download:`Jurkat — Train and evaluate <tutorials/single_perturbation/Jurkat/03_train_and_evaluate.ipynb>`
* :download:`K562 — Prepare expression data <tutorials/single_perturbation/K562/01_preprocess.ipynb>`
* :download:`K562 — Build biological priors <tutorials/single_perturbation/K562/02_build_priors.ipynb>`
* :download:`K562 — Train and evaluate <tutorials/single_perturbation/K562/03_train_and_evaluate.ipynb>`
* :download:`K562 — Reweight prior edges <tutorials/single_perturbation/K562/04_NRAM_fig6.ipynb>`
* :download:`K562 — Evaluate networks and identify gene groups <tutorials/single_perturbation/K562/05_groups_modules_tSNE_fig7.ipynb>`
* :download:`K562 — Link perturbation groups to gene modules <tutorials/single_perturbation/K562/06_bipartite_network_fig7.ipynb>`
* :download:`K562 — Transfer Jurkat priors to K562 <tutorials/single_perturbation/K562/07_fusepert_prior_transfer_fig7d.ipynb>`
* :download:`RPE1 — Prepare expression data <tutorials/single_perturbation/RPE1/01_preprocess.ipynb>`
* :download:`RPE1 — Build biological priors <tutorials/single_perturbation/RPE1/02_build_priors.ipynb>`
* :download:`RPE1 — Train and evaluate <tutorials/single_perturbation/RPE1/03_train_and_evaluate.ipynb>`

Cross-context prediction
~~~~~~~~~~~~~~~~~~~~~~~~

* :download:`Frangieh21_IFNg — Prepare expression data <tutorials/cross_context/Frangieh21_IFNg/01_preprocess.ipynb>`
* :download:`HepG2 — Prepare expression data <tutorials/cross_context/HepG2/01_preprocess.ipynb>`
* :download:`HepG2 — Build biological priors <tutorials/cross_context/HepG2/02_build_priors.ipynb>`
* :download:`Jurkat — Prepare expression data <tutorials/cross_context/Jurkat/01_preprocess.ipynb>`
* :download:`Jurkat — Build biological priors <tutorials/cross_context/Jurkat/02_build_priors.ipynb>`
* :download:`K562 — Prepare expression data <tutorials/cross_context/K562/01_preprocess.ipynb>`
* :download:`K562 — Build biological priors <tutorials/cross_context/K562/02_build_priors.ipynb>`
* :download:`K562 — Train and evaluate <tutorials/cross_context/K562/03_train_and_evaluate.ipynb>`
* :download:`RPE1 — Prepare expression data <tutorials/cross_context/RPE1/01_preprocess.ipynb>`
* :download:`RPE1 — Build biological priors <tutorials/cross_context/RPE1/02_build_priors.ipynb>`

Norman gene pairs
~~~~~~~~~~~~~~~~~

* :download:`Norman / combination_holdout — Prepare expression data <tutorials/double_perturbation/Norman/combination_holdout/01_preprocess.ipynb>`
* :download:`Norman / combination_holdout — Build biological priors <tutorials/double_perturbation/Norman/combination_holdout/02_build_priors.ipynb>`
* :download:`Norman / combination_holdout — Train and evaluate <tutorials/double_perturbation/Norman/combination_holdout/03_train_and_evaluate.ipynb>`
* :download:`Norman / gene_holdout — Prepare expression data <tutorials/double_perturbation/Norman/gene_holdout/01_preprocess.ipynb>`
* :download:`Norman / gene_holdout — Build biological priors <tutorials/double_perturbation/Norman/gene_holdout/02_build_priors.ipynb>`
* :download:`Norman / gene_holdout — Train and evaluate <tutorials/double_perturbation/Norman/gene_holdout/03_train_and_evaluate.ipynb>`
