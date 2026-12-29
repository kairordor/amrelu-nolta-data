# AMReLU: per-seed results

Result tables for the manuscript on Activity-Modulated ReLU (AMReLU) submitted to
*Nonlinear Theory and Its Applications, IEICE* (NOLTA). This repository contains data only.

The image data sets are public and are not copied here:
[CIFAR-10 and CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html),
[SVHN](http://ufldl.stanford.edu/housenumbers/).

## Folders

| Folder | Content | Used for |
|---|---|---|
| `01_cifar10_batch_size` | CIFAR-10, ReLU and AMReLU-B, batch sizes 1, 16, 32, 128 (240 models): accuracy, training curves, ASR, thresholds, alpha/omega, BN values | Tables II, A-I; Figs. 1-3, B-1 to B-4 |
| `02_noise_robustness` | Accuracy of seven rules under Gaussian noise (315 models) | Tables V, VI; Fig. 4 |
| `03_activation_probes_interventions` | ASR profiles, linear probes, support and threshold interventions (180 models) | Tables VII-X, XIII, C-II; Figs. 5-9, B-5 to B-7 |
| `04_probe_controls` | Probes with uniform, positive-first, energy-matched and top-k controls | Table XII |
| `05_control_checks` | Energy-matching error, positive-first and native mask agreement, mask overlap, relocation and shuffle distances | Probe-control and support-intervention sections |
| `06_threshold_shifts` | Accuracy drop under single-site threshold shifts (315 models) | Table XIV |
| `07_threshold_replacement` | Threshold replacement, shifts scaled by effective RMS, AMReLU-S probes, count-only and energy-only probes, AMReLU-B batch companions | Tables IX-XI, XIV, XV, C-III |
| `splits` | Image indices of the training, held-out, probe-fitting and diagnostic subsets | All cross-data-set experiments |

Table C-I compares held-out and test values from folders 02 to 04 and 06.
`held_out` is the split taken from the training set; `test` is the official test set. In folder 03
both are in the same files, in the column `split` (`validation` = held-out).

## Names

| In the files (`method`) | In the paper |
|---|---|
| `relu` | ReLU |
| `static` | AMReLU-S |
| `current` | AMReLU-C |
| `previous` | AMReLU-P |
| `history_fixed` | AMReLU-F |
| `history_learned` | AMReLU-H |
| `legacy_amrelu` | AMReLU-B |

- `architecture`: `plain`, `vgg16` (VGG16-style), `resnet20`. `seed`: 0, 4, 42, 56, 104.
- `layer` / `site`: activation site in forward order, starting at 1.
- `sigma`: SD of the Gaussian input noise. `repeat` / `noise_repeat`: noise realization.
- `model_key` (folder 01): `bnb` = trainable BN shift, `bnnb` = zero BN shift; `skip` / `plain` = ResNet-20 with / without shortcuts.
- `view` (probes): `retained` = native selection, `random_retained` = uniform control,
  `positive_random_retained` = positive-first control, `energy_random_retained` = energy-matched control,
  `post` = output probe.
- `mode` (interventions): `random_support` = relocation, `shuffle_survivors` = within-support shuffle,
  `threshold_shift` = shift by `dose` x RMS, `threshold_shift_norm` = the same with RMS matching.
- `mode` (replacement): `mean` = mean threshold of the site, `reassigned` = threshold of another image.
- `images`: `diagnostic` = 1,000-image subset, `heldout` / `full` = all held-out / all test images.
- Accuracies are in percent and `accuracy_drop_pp` in percentage points.
- In folder 01, `asr`, `threshold`, `alpha` and `omega` are per site; `bn_plain_per_seed.csv` has channel means.

## Files

`*_per_seed`, `*_cells`, `per_run_*` and `*_per_model` are individual measurements; `*_mean_sd`, `by_site`,
`contrasts` and the `summary` folders are aggregates. Large tables are gzip-compressed
(`pandas.read_csv` opens them directly).
