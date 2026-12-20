# CPT-RAG research core

Selected numerical tools, retrieval questions, evidence-coverage arithmetic, and
framework interfaces for knowledge-assisted cone penetration test interpretation.

## Contents

- [Engineering interactions](engineering-scenarios/) and [numerical outputs](engineering-scenarios/predictions.csv) for 17 commissions and two parameter-expansion tests.
- `benchmarks/`: literature and standards questions, scoring structures, and
  source metadata. See [the benchmark guide](docs/benchmarks.md).
- `cpt_core/`: Bayesian error calibration, correlated fusion, weight optimization,
  prediction intervals, local cone-factor calibration, Bayesian regression, and
  evidence-coverage arithmetic.
- `docs/framework.md`: roles and interface boundaries in the engineering framework.
- `examples/`: a deterministic synthetic calculation and a scoring example.
- `tests/`: focused numerical and scoring checks.

## Run

Python 3.10 or newer and NumPy/SciPy are required. From this directory:

```sh
python -m pip install -r requirements.txt
python -m examples.synthetic_analysis
python -m examples.score_example
python -m unittest discover -s tests -v
```

The numerical example prints JSON. Its data are synthetic and are not the
measurements or results used in the paper. It requires no model API or network.

The fusion API accepts predictions from the selected methods. For a comparison
with and without a standards-derived prior, retain the same matrix columns and
change only the prior center. See [the numerical guide](docs/numerics.md).
