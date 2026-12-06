# Learned Stage-Wise Curvature Tuning

This repository accompanies the Flowers102 and Food101 experiments reported in
the manuscript. Each notebook contains the ResNet configuration, commands,
and recorded outputs for seeds 42, 43, and 44 at 20 and 30 epochs.

| Dataset | ResNet-18 | ResNet-50 |
| --- | --- | --- |
| Flowers102 | [Notebook](notebooks/Flowers102%20-%20ResNet-18.ipynb) | [Notebook](notebooks/Flowers102%20-%20ResNet-50.ipynb) |
| Food101 | [Notebook](notebooks/Food101%20-%20ResNet-18.ipynb) | [Notebook](notebooks/Food101%20-%20ResNet-50.ipynb) |

The experiments compare the ReLU baseline, S-CT with one beta selected on
the validation split, and learned SW-CT with four stage betas. The SW-CT
notebooks include both fixed and random beta initialization.

## Running the experiments

Clone the repository and use a Linux Python environment with a compatible
CUDA build of PyTorch and torchvision. From the repository root, run:

```bash
cd src/curvature-tuning
python -m pip install -r requirements.txt
```

`generalization_ct.py` runs the ReLU baseline and S-CT.
`generalization_stagewise_ct.py` runs learned SW-CT. The notebooks list the
arguments and environment setup used for each experiment. If you already
cloned the repository outside `/content`, point the notebook's setup cells at
your checkout. On a single-GPU machine, change any
`CUDA_VISIBLE_DEVICES=1` in the notebook commands to `CUDA_VISIBLE_DEVICES=0`.
If GitHub cannot render a large notebook, open the downloaded copy in Jupyter
or VS Code.

## Attribution

The experiments build on *Curvature Tuning: Provable Training-free Model
Steering From a Single Parameter* by Leyang Hu, Matteo Gamba, and Randall
Balestriero (NeurIPS 2025).

- [Original paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/57cc9268e06500c7681e58829dca4a07-Abstract-Conference.html)
- [Original implementation](https://github.com/Leon-Leyang/curvature-tuning)
