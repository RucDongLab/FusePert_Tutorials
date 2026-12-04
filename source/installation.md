# Installation and data setup

To run the examples, download the repository and open a terminal at its root. To read the results online, go directly to [the K562 tutorial](tutorials/single_perturbation/K562/01_preprocess.ipynb).

**Code availability.** The FusePert source code will be released publicly after the paper is published. Until then, you can read the example code and inspect the saved outputs in the tutorial notebooks.

## Reading and running the examples

All 37 notebooks include saved outputs that can be viewed on GitHub. To rerun them, you will need a separate FusePert environment and the data specified in each notebook. This tutorial repository does not distribute the FusePert implementation, its installer, or standalone analysis scripts. Of the archived runs, 33 report FusePert 1.1.0 and four do not report a version. For K562 network clustering, consult the notebook for the additional analysis helper it expects.

## What to download

The [downloads page](downloads.rst) lists bundled data resources, fixed splits and individual notebooks. Large expression matrices, gene embeddings and most prior resources are separate downloads. Each notebook lists its own sources and destination filenames before the first processing step. Keep the directory names and case shown in those tables.

| Location | Contents |
|---|---|
| `Data/datasets/` | Destination for separately downloaded raw and reference expression data. |
| `Data/resources/` | Shared prior inputs and the supplied K562 network-analysis files. |
| `Data/splits/` | Fixed assignments for the included protocols. |
| `fusepert_workspace/` | Generated preprocessing files, priors, checkpoints and results. |

Paths beginning with `/example/` in saved output stand in for the original machine's local paths. The notebooks use your project root when executed. Training requires enough local memory, disk space and compute for the selected dataset.
