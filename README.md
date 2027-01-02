# Coin, Dice & the Central Limit Theorem

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

This repository is a collection of computational probability experiments built with Python and Jupyter notebooks. It explores how repeated random trials produce empirical probabilities, how sample statistics vary, and how the distribution of sample means changes as sample size grows.

The project combines familiar examples, such as coin tosses and dice rolls, with a more focused investigation of the Central Limit Theorem (CLT). The simulations are intended to make core statistical ideas visible and reproducible: the notebooks show the setup, calculations, figures, and interpretation together.

## Research question

The central experiment asks: **How does the distribution of sample means change as the number of observations in each sample increases?** To investigate this, the CLT notebook starts with a positively skewed exponential population, repeatedly draws samples, and calculates each sample's mean. It then compares the distributions of those means across several sample sizes.

This design is useful because the population is visibly non-normal. It lets the experiment compare the shape of the original observations with the shape of averages formed from repeated samples. The analysis also tracks whether the sample means remain centered near the population mean and whether their variability decreases in line with the theoretical standard error.

For independent observations with population standard deviation \(\sigma\), the standard error of the sample mean is

\[
SE(\bar{X}) = \frac{\sigma}{\sqrt{n}},
\]

where \(n\) is the number of observations in each sample. As \(n\) increases, the sample means are expected to cluster more tightly around the population mean. Under the usual CLT conditions, their distribution also approaches a normal shape. The theorem describes the sampling distribution of the mean; it does not say that the original population becomes normal.

## Experiments in this repository

- **Central Limit Theorem** (`central_limit_theorem.ipynb`): generates repeated samples from an exponential population, calculates sample means at different sample sizes, and examines distribution shape, mean, skewness, and standard error.
- **Sampling distribution** (`sampling_distribution.ipynb`): compares an exponential population with the distribution of means from repeated samples, highlighting the difference between individual observations and a sample statistic.
- **Coin toss simulation** (`coin_toss_simulation.ipynb`): explores observed heads and tails and how experimental proportions behave over repeated tosses and changing trial counts.
- **Dice roll simulation** (`dice_roll_simulation.ipynb`): simulates dice outcomes and examines the frequencies and probabilities produced by repeated rolls.

The notebooks use NumPy for random sampling and numerical calculations, Pandas for organizing results, Matplotlib for plots, and SciPy for statistical analysis. Parameters such as sample sizes, repetition counts, and random seeds are defined in the notebooks and can be adjusted to explore different outcomes.

## Selected figures

### Sampling distributions across sample sizes

This figure compares the distributions of sample means generated from the skewed population. As the sample size grows, the distributions are expected to become more symmetric and concentrated around the population mean.

![Sampling distributions of the mean across sample sizes](figures/clt_sampling_dist_size.png)

### Empirical and theoretical comparison

The experiment compares simulated behavior with theoretical expectations. The comparison helps show how finite simulation results relate to the predicted properties of sample means, while allowing for random variation.

![Comparison of empirical and theoretical results](figures/empirical_vs_theoretical.png)

### Coin-toss proportions

Repeated coin-toss experiments show how observed proportions can vary between runs and how they behave as the number of tosses increases.

![Heads proportions across repeated coin tosses](figures/subplots_of_heads_proportion.png)

## Getting started

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- The packages listed in [`requirements.txt`](requirements.txt): NumPy, Pandas, Matplotlib, and SciPy

### Install and open the notebooks

From this project directory, install the dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open a notebook from the `notebooks/` folder. For the full CLT investigation, start with `central_limit_theorem.ipynb`. Run its cells from top to bottom so the population, samples, calculated statistics, and visualizations are created in order. The other notebooks can be run independently.

## Reproducibility and interpretation

The notebooks define their simulation parameters and, where used, random seeds. A fixed seed makes a run repeatable with the same software and settings. Changing the seed or parameters will change the simulated observations, so individual plotted values may differ across configurations.

Simulation results are estimates based on a finite number of generated observations. Small differences between empirical values and theoretical values are expected. Interpret the plots as evidence about the behavior of the simulated experiments, not as exact values for every possible sample.

## Scope and limitations

These notebooks provide an educational, simulation-based investigation. The CLT study uses an exponential population and a finite set of sample sizes and repetitions. Its results illustrate the theorem under those choices; they do not establish behavior for every population or every sampling design. The interpretation depends on assumptions such as independent sampling and a population with finite mean and variance. The coin and dice simulations likewise illustrate repeated-trial behavior under the probabilities and settings used in their notebooks.

## Security

For instructions on reporting a suspected vulnerability, see [SECURITY.md](SECURITY.md).

## License

This project is distributed under the [MIT License](LICENSE). You may use, modify, and redistribute it under the terms in that file.
