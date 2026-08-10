# Multitask Scanning Probe Microscopy

Code accompanying **"Multitask Scanning Probe Microscopy"**
A. Raghavan, Y. Liu, I. Mercer, J. P. Maria, S. V. Kalinin

Conventional autonomous SPM decides *where* to measure next. This decides
*where* and *which measurement protocol* jointly, in a live closed loop on an
operating microscope.

Scanning probe modalities are treated as correlated tasks of a multitask
Gaussian process. A measurement in one mode updates the predicted landscape for
the other through a learned task covariance, so both response maps can be
reconstructed without acquiring every mode at every site. The controller picks
a (location, mode) pair, reconfigures the instrument, measures, and updates the
joint model.

Demonstrated on a composition-spread AlScN wafer using tapping-mode and DART
topography: 35 scans over 1,117 candidate positions, 5 paired seed sites
followed by 25 autonomously selected measurements.

## Contents

| File | |
|---|---|
| `MTGP_SPM_closed_loop.ipynb` | The experiment. ICM model, acquisition function, instrument control, closed loop. Outputs are preserved — the full 25-step run is visible without executing anything. |

## Requirements

`aespm`, `gpytorch`, `torch`, `numpy`, `scipy`, `matplotlib`

Sections 1–5 of the notebook (grid, ICM model, acquisition) are
hardware-independent. Running the loop needs an Oxford Instruments Asylum
Research AFM with a motorized large-sample stage, driven through
[aespm](https://github.com/RichardLiuCoding/aespm).

## Citation

```bibtex
@article{raghavan2026multitask,
  title  = {Multitask Scanning Probe Microscopy},
  author = {Raghavan, Aditya and Liu, Yu and Mercer, Ian and
            Maria, Jon-Paul and Kalinin, Sergei V.},
  journal= {Journal of Applied Physics},
  year   = {2026}
}
```

## Known issues

Two defects were found in the model code after the experiment. They affect the
reported hyperparameters and uncertainties, not the measurement trajectory, and
are documented with fixes in the final section of the notebook.

## License

MIT
