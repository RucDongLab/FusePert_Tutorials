FusePert tutorials
==================

FusePert predicts how gene perturbations change expression. These notebooks take you from a count matrix and a fixed target split to a fitted model, held-out predictions and gene networks inferred from the checkpoint.

**Code availability.** The FusePert source code will be released publicly after the paper is published. The tutorial notebooks, including their example code and saved outputs, are available now.

.. figure:: _static/fusepert-overview.png
   :alt: FusePert combines gene descriptions with four biological graphs, encodes the basal cell state, and predicts expression changes after perturbation. The final panel shows prediction and network inference tasks.
   :width: 100%

   **Figure 1. Overview of FusePert.** Gene descriptions and biological graphs are combined to encode perturbation targets and expression readouts (a). The basal cell state encoder (b) and decoder (c) predict perturbed gene expression. Panel d shows the prediction and network analysis tasks.

**New to FusePert?** Read the :doc:`installation and data guide <installation>`, then open :doc:`the K562 walkthrough <tutorials/single_perturbation/K562/01_preprocess>`. It is the shortest path from preprocessing to the optional network analyses.

**Comparing experiments?** Use :doc:`cross-context` for transfer across cellular contexts or :doc:`paired` for the Norman gene-pair experiments. Every tutorial page displays saved outputs. You can read the pages without a GPU.

.. toctree::
   :maxdepth: 1

   installation
   single
   cross-context
   paired
   networks
   downloads
