---
id: dev-multiple-networks
title: Managing Multiple Chemical Networks
---

# Managing Multiple Chemical Networks

% ===== BEGIN MULTINET_DOCS_GATE =====
% TEMPORARY version note; remove with the rest of MULTINET_DOCS_GATE (see conf.py).
```{note}
This page describes UCLCHEM releases **after v4.0.0** and the development version (the `develop` branch). The workflow and build commands below, including the use of [uv](https://docs.astral.sh/uv/), are not available in v4.0.0 or earlier.
```
% ===== END MULTINET_DOCS_GATE =====

Each UCLCHEM installation can only contain one chemical network at a time, because the network is compiled directly into the Fortran extension rather than loaded at runtime. If your research needs more than one network -- comparing a deuterium network against a standard one, say, or running several projects side by side -- you need more than one installation. This guide covers how to set that up reliably.

If you only ever use one network, nothing here applies to you; see [Installation](../getting-started/installation.md) and the [MakeRates Guide](../user-guide/makerates.md) as usual.

## Why One Install, One Network

[MakeRates](../user-guide/makerates.md) writes `network.f90`, `odes.f90`, `species.csv` and the other generated files into `src/fortran_src/`, and `pip install .` (or `uv pip install .`) compiles those into the `uclchemwrap` extension module. Since Python only allows one `uclchemwrap` to be importable per environment, whichever network was most recently compiled is the only one available there. Running MakeRates again overwrites the generated files for whatever network you ran it with last; it does not add a second network alongside the first.

```{important}
This is true regardless of which installer you use -- pip, conda, or [uv](https://docs.astral.sh/uv/). None of them change how the network is baked into the binary. What differs between them is how cheap it is to maintain several separate environments, one per network, which is the actual solution.
```

## Recommended: One Checkout Per Network

The simplest, safest pattern is a separate clone of the repository for each network, each with its own environment:

```bash
git clone https://github.com/uclchem/UCLCHEM.git network_a
cd network_a
# edit Makerates/user_settings.yaml, or point MakeRates at a different one
cd Makerates && python MakeRates.py && cd ..
uv sync --group build --extra dev
```

Repeat for `network_b`, `network_c`, and so on. Each checkout has its own `src/fortran_src/` and its own build directory, so nothing you do in one can affect another. This also keeps each network's MakeRates configuration under version control alongside the code it produced, which the [MakeRates Guide](../user-guide/makerates.md) already recommends for a single network.

Without uv, the equivalent is a conda environment or virtualenv per checkout:

```bash
conda create -n network_a python=3.12
conda activate network_a
pip install --no-build-isolation -e .
```

## Reusing One Checkout

If you would rather not keep several full clones, you can build several networks from one checkout into several environments -- but only with **non-editable** installs, built one at a time:

```bash
cd Makerates && python MakeRates.py && cd ..   # network A's user_settings.yaml
uv venv .venv-a
uv pip install --python .venv-a/bin/python .    # no -e

cd Makerates && python MakeRates.py && cd ..   # switch to network B's settings
uv venv .venv-b
uv pip install --python .venv-b/bin/python .    # no -e
```

A non-editable install copies the compiled extension into that environment's `site-packages` at install time. Once both `.venv-a` and `.venv-b` exist, switching networks means switching which interpreter you invoke (`.venv-a/bin/python your_script.py` vs. `.venv-b/bin/python your_script.py`); neither install needs to be rebuilt again unless you change that network further.

```{warning}
Do not do the above with editable installs (`-e .` / `pip install --no-build-isolation -e .`). An editable install rebuilds on import by checking the build directory inside the checkout for changes, and that build directory is shared by every environment that was editably installed from the same checkout. If `.venv-a` and `.venv-b` are both editable installs of one checkout, running MakeRates again and importing `uclchem` from *either* environment will rebuild toward whatever network is currently on disk -- not whatever network that environment was originally built with. You will not get an error; you will silently get the wrong network.
```

Editable installs are fine when you only keep one network active in a given checkout, which is the normal case covered in the Development Installation section of [Installation](../getting-started/installation.md).

## Verifying Which Network Is Active

Before trusting results from an environment you are not sure about, check what it actually has compiled in:

```python
from uclchem.constants import n_species
import uclchem.model as model

print(n_species)
print(model.get_species_names()[:10])
```

`n_species` and `get_species_names()` read directly from the compiled extension, so they reflect whatever network is actually in that environment, not whatever you meant to build.

## Inspecting a Network Without Touching Your Install

MakeRates' `output_directory` setting writes the generated files somewhere other than `src/fortran_src/`, so you can look over a candidate network before deciding to build it:

```yaml
output_directory: "networks/deuterium_test/"
```

This only generates and inspects the files -- it does not itself produce a second installable network. To actually build with it, copy (or point MakeRates back at the default location and regenerate) into `src/fortran_src/` as usual.

## Best Practices

- **Name your environments after their network**, not generically (`network_deuterium`, not `venv2`), so you do not have to guess what is installed where months later.
- **Keep each network's `user_settings.yaml` under version control** next to the checkout it belongs to -- this is doubly important once you have several checkouts to keep straight.
- **Verify before you trust**: run the `n_species`/`get_species_names()` check above after switching environments, especially after reusing one checkout for several networks.
- **Prefer separate checkouts over shared ones** unless disk space is a real constraint; it removes the editable-install failure mode above entirely.

## Further Reading

- [MakeRates Guide](../user-guide/makerates.md) for how to configure and generate a network
- [Installation](../getting-started/installation.md) for the editable vs. non-editable install distinction
- [Chemical Networks Overview](../user-guide/chemical-networks.md)
