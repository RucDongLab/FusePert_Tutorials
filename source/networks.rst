K562 network analysis
=====================

Use the checkpoint from :doc:`K562 training <tutorials/single_perturbation/K562/03_train_and_evaluate>`. The four notebooks have different inputs:
 
* **04** compares prior edges at each attention layer using the fitted K562 checkpoint.
* **05** derives the response and functional networks, benchmarks them and saves the group and module assignments.
* **06** reads the atlas saved by **05** and plots group–module associations.
* **07** adds Jurkat-derived priors and compares K562 fits. Use the trained Jurkat checkpoint or the supplied transfer bundle. Stages 04–06 are not prerequisites for 07.

.. toctree::
   :maxdepth: 1

   Reweight prior edges <tutorials/single_perturbation/K562/04_NRAM_fig6>
   Evaluate networks and identify gene groups <tutorials/single_perturbation/K562/05_groups_modules_tSNE_fig7>
   Link perturbation groups to gene modules <tutorials/single_perturbation/K562/06_bipartite_network_fig7>
   Transfer Jurkat priors to K562 <tutorials/single_perturbation/K562/07_fusepert_prior_transfer_fig7d>
