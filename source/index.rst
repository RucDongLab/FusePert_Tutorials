FusePert tutorials
==================

FusePert predicts how gene perturbations change expression. These notebooks take you from a count matrix and a fixed target split to a fitted model, held-out predictions and gene networks inferred from the checkpoint.

**New to FusePert?** Read the :doc:`installation and data guide <installation>`, then open :doc:`the K562 walkthrough <tutorials/single_perturbation/K562/01_preprocess>`. It is the shortest path from preprocessing to the optional network analyses.

**Comparing experiments?** Use :doc:`cross-context` for transfer across cellular contexts or :doc:`paired` for the Norman gene-pair experiments. Every tutorial page displays saved outputs. You can read the pages without a GPU.

.. figure:: _static/k562-maps.png
   :alt: Two t-SNE projections of K562 gene representations, colored by perturbation group and functional module.
   :width: 95%

   Perturbation groups and functional modules from the saved K562 tutorial checkpoint. :doc:`Explore the network analysis <networks>`.

.. toctree::
   :maxdepth: 1

   installation
   single
   cross-context
   paired
   networks
   downloads
