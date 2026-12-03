Single-gene prediction
======================

Predict the response to a target that was held out of training. Each dataset has a fixed split and its own three-stage workflow.

K562 essential-gene screen
--------------------------

Start here. The checkpoint from stage 03 is also the input for the K562 network tutorials.

.. toctree::
   :maxdepth: 1

   Prepare expression data <tutorials/single_perturbation/K562/01_preprocess>
   Build biological priors <tutorials/single_perturbation/K562/02_build_priors>
   Train and evaluate <tutorials/single_perturbation/K562/03_train_and_evaluate>


Adamson K562 screen
-------------------

Recover counts and correct the perturbation labels before fitting the model.

.. toctree::
   :maxdepth: 1

   Prepare expression data <tutorials/single_perturbation/Adamson2016/01_preprocess>
   Build biological priors <tutorials/single_perturbation/Adamson2016/02_build_priors>
   Train and evaluate <tutorials/single_perturbation/Adamson2016/03_train_and_evaluate>


H1 embryonic stem cells
-----------------------

Use the fixed Arc Virtual Cell Challenge assignments.

.. toctree::
   :maxdepth: 1

   Prepare expression data <tutorials/single_perturbation/AIVC2025/01_preprocess>
   Build biological priors <tutorials/single_perturbation/AIVC2025/02_build_priors>
   Train and evaluate <tutorials/single_perturbation/AIVC2025/03_train_and_evaluate>


Jurkat
------

The stage 03 checkpoint can also supply the source networks for the Jurkat-to-K562 transfer tutorial.

.. toctree::
   :maxdepth: 1

   Prepare expression data <tutorials/single_perturbation/Jurkat/01_preprocess>
   Build biological priors <tutorials/single_perturbation/Jurkat/02_build_priors>
   Train and evaluate <tutorials/single_perturbation/Jurkat/03_train_and_evaluate>


RPE1
----

Prepare, train and evaluate on the RPE1 cohort.

.. toctree::
   :maxdepth: 1

   Prepare expression data <tutorials/single_perturbation/RPE1/01_preprocess>
   Build biological priors <tutorials/single_perturbation/RPE1/02_build_priors>
   Train and evaluate <tutorials/single_perturbation/RPE1/03_train_and_evaluate>


HepG2
-----

Prepare, train and evaluate on the HepG2 cohort.

.. toctree::
   :maxdepth: 1

   Prepare expression data <tutorials/single_perturbation/HepG2/01_preprocess>
   Build biological priors <tutorials/single_perturbation/HepG2/02_build_priors>
   Train and evaluate <tutorials/single_perturbation/HepG2/03_train_and_evaluate>
