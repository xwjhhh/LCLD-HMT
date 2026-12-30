# WM10 Colab experiment code

This repository contains the supplemental experiment scripts and a Colab L4 setup notebook.

## Paper results on LAFAN1

Table 1 from *Learning to Correct Local Deviations in Humanoid Motion Tracking via Deferred Aggregation*.

On a simulated Unitree G1, combining the peak deviation penalty and part-wise trajectory encoding raises the strict pass rate from **60.78% to 88.83%** and reduces root position error from **75.0 to 55.1 cm** with **60% fewer policy parameters**.

We evaluate each configuration after 3,500 training iterations on 40 LAFAN1 training clips. Each of 8 seeds contributes 4 rollouts per clip, for 1,280 rollouts per configuration. We report total pass counts and mean ± sample standard deviation across seeds for rates, returns and errors.

### Strict tracking and return

| Configuration | Params (M) | Strict passes | Pass rate (%) ↑ | Normalized return ↑ | Worst-4 ↑ |
| --- | ---: | ---: | ---: | ---: | ---: |
| BlinkMimic | 9.12 | 778 | 60.78 ± 2.89 | 0.861 ± 0.002 | 0.822 ± 0.005 |
| + Peak penalty only | 9.12 | 1,126 | 87.97 ± 3.94 | 0.861 ± 0.002 | 0.820 ± 0.005 |
| + Part encoding only | 3.67 | 877 | 68.52 ± 2.99 | 0.878 ± 0.002 | 0.834 ± 0.004 |
| + Both (ours) | 3.67 | 1,137 | 88.83 ± 2.33 | 0.877 ± 0.002 | 0.835 ± 0.003 |

A strict pass requires the pelvis, ankles and wrists to stay within 25 cm of the reference along their respective local z axes, with pelvis rotation error at most 1 radian throughout the clip. All rollouts pass the regular root-only check. Worst-4 averages the four lowest clip returns for each seed.

### Tracking errors

| Configuration | Root position (cm) ↓ | Body position (cm) ↓ | Body orientation (°) ↓ | Joint angle (°) ↓ |
| --- | ---: | ---: | ---: | ---: |
| BlinkMimic | 75.0 ± 5.0 | 3.45 ± 0.04 | 7.25 ± 0.09 | 4.26 ± 0.09 |
| + Peak penalty only | 74.6 ± 5.0 | 3.42 ± 0.08 | 7.16 ± 0.22 | 4.21 ± 0.16 |
| + Part encoding only | 54.0 ± 4.4 | 3.34 ± 0.05 | 6.58 ± 0.15 | 4.02 ± 0.13 |
| + Both (ours) | 55.1 ± 3.9 | 3.33 ± 0.05 | 6.64 ± 0.12 | 4.02 ± 0.07 |

These results cover the eight-seed deferred aggregation study. The [early three-seed runs](paper_experiments/README.md#early-main-experiment) and the [residual transfer experiment](experiments/20261229_residual_transfer/README.md) are separate studies.

## Getting started

- Start with [Colab setup](colab_setup.ipynb).
- Read the [experiment package guide](wm10_supplement/README.md).
- Check the [task checklist](wm10_supplement/TASKS.md).
- For the early three-seed main experiments and the six comparison baselines, see the [paper experiment source and run guide](paper_experiments/README.md).
- The redesigned method is recorded in the [first-upload experiment record](experiments/20261229_residual_transfer/README.md); it contains no unmeasured scores.

The repository does not contain the manuscript source, model weights, or motion datasets. Put the paper runtime ZIP and licensed assets in your own Google Drive, then follow the Colab notebook. Use only the one explicitly selected task first.

The wm10_supplement runner defaults to physical GPU 1 for the original shared server. Colab has one visible GPU, so the notebook explicitly selects physical GPU 0. The runner does not access GPU 0 on the shared server unless that setting is changed.

## License

The original software contributions for this project are available under the [MIT License](LICENSE). Bundled upstream code retains its own copyright and license terms:

- BlinkMimic-derived code: [MIT license](paper_experiments/LICENSE) and [third-party notices](paper_experiments/THIRD_PARTY_NOTICES.md).
- InstantTrack: [v1.2 license](paper_experiments/baselines/upstream/it12/LICENSE) and [v1.4 license](paper_experiments/baselines/upstream/it14/LICENSE), with notices alongside each snapshot.
- XMimic: [MIT license](paper_experiments/baselines/upstream/xm/LICENSE) with notices alongside the snapshot.
- HumanTracker evaluation geometry: [Apache License 2.0](paper_experiments/evaluation/humantracker_upstream/LICENSE). NDM Gym is an external dependency and is not redistributed here.

The project license does not grant rights to the manuscript, motion datasets, robot assets, or model weights. Obtain external inputs under their own terms.

The retired TERM25_B00 endpoint table and its result receipts are not part of the current tree. The new method record starts from an empty result schema and must be filled only after a fresh evaluation.

## Local updates

Edit the files in wm10_supplement/, review git diff, then run git add, git commit, and git push. In Colab, pull the latest commit before starting a new run. Keep private credentials, model weights, motion files, logs, and run outputs out of Git.
