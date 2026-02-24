# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **Keras Deep Learning on Graphs (keras-dgl)**, a Python library providing custom Keras layers for graph neural networks. It is a pure Python library with no web services, databases, or Docker dependencies.

### Python environment

The codebase requires **Python 3.6** with legacy packages:
- `tensorflow==1.15.5` (TF 1.x, not TF 2.x)
- `keras==2.2.5` (standalone Keras with `keras.engine.topology.Layer`, `keras.layers.recurrent.Recurrent`, `keras.legacy.interfaces`)
- `numpy`, `scipy`, `pandas`, `scikit-learn`, `h5py`
- `mkdocs<1.2` and `python-markdown-math` (for docs)

A **conda environment** (`keras-dgl`) is set up at `$HOME/miniforge3/envs/keras-dgl`. The system Python 3.12 is **not compatible** with this codebase.

### Running code

Always use the conda environment Python and set `PYTHONPATH` to the repo root:

```bash
export CONDA_ENV=$HOME/miniforge3/envs/keras-dgl
export PYTHONPATH=/workspace:$PYTHONPATH
cd /workspace/examples
$CONDA_ENV/bin/python gcnn_node_classification_example.py
```

### Key gotchas

- **No `setup.py` or `requirements.txt`** exists in the repo. Dependencies must be inferred from imports.
- **`PYTHONPATH=/workspace`** must be set when running example scripts, since `keras_dgl` is not installed as a package.
- Example scripts assume `cwd` is `examples/` (data paths like `data/cora/` are relative to `examples/`).
- TF 1.15 deprecation warnings (e.g., `tf.get_default_graph`, `tf.Session`) are expected and harmless.
- The `mkdocs.yml` uses the deprecated `pages` key; use `mkdocs<1.2` to build docs.

### Running examples

| Example | Command (from `examples/`) |
|---|---|
| Graph CNN node classification (Cora) | `$CONDA_ENV/bin/python gcnn_node_classification_example.py` |
| Multi-Graph CNN graph classification (MUTAG) | `$CONDA_ENV/bin/python multi_gcnn_graph_classification_example.py` |
| Graph Attention CNN node classification (Cora) | `$CONDA_ENV/bin/python graph_attention_cnn_node_classification_example.py` |
| Multi-Graph Attention CNN graph classification (MUTAG) | `$CONDA_ENV/bin/python multi_graph_attention_cnn_graph_classification_example.py` |

### Building docs

```bash
cd /workspace && $CONDA_ENV/bin/mkdocs build
```

### Linting / Testing

There are no automated tests or linting configuration in this repo. The primary way to validate code is by running the example scripts.
