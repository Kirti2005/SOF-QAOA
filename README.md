# SOF-QAOA: budgeted selective protection of image regions

Research code for the paper *Leakage-Aware Selective Image Encryption: Budgeted Block Protection as a QUBO with a Simulated QAOA Benchmark* (Khurana, Yashasvi, Gupta, Jain; NSUT).

> **Status: research code, not audited.** Confidentiality and integrity come only from standard
> primitives (AES-256-GCM-SIV, Argon2id, HKDF). Nothing in the allocation or the QAOA part provides
> secrecy. QAOA is **simulated** and shows **no advantage** over classical solvers.

## What it does
Some images are only partly secret (a face, a plate, a form field). Every 16x16 block gets one level:

| level | public preview shows | secret stream holds | cost |
|---|---|---|---|
| 0 clear | the block | nothing | 0 |
| 1 partial | low nibble of every sample | high nibble | 2 |
| 2 full | a constant | the whole block | 4 |

The preview, header and image size are bound to the ciphertext as AEAD associated data, so any change is
detected. The level map is stored in the sealed payload but is visible in the preview. Choosing the levels
under a budget is a one-hot QUBO; the leakage of level 1 is **measured** per block by a phase-unwrapping
attack on the public low nibbles. Full-image encryption (all blocks level 2) remains the default via
`encrypt`.

## Quick start
```bash
pip install numpy scipy scikit-image scikit-learn pandas matplotlib pillow cryptography pytest
python -m pytest tests                      # 10 tests: round trips, tamper, wrong secret, preview

# selective protection of a box (ROW COL HEIGHT WIDTH), budget = share of full-box encryption cost
export SOF_PASSWORD='a long password'        # or omit to be prompted
python -m sof.cli protect  photo.png photo.sofs --box 150 135 125 125 --budget 0.5
python -m sof.cli preview  photo.sofs preview.png      # what anyone without the key sees
python -m sof.cli unprotect photo.sofs restored.png    # exact pixels back

# whole-image encryption (default mode)
python -m sof.cli keygen my.key
python -m sof.cli encrypt photo.png photo.sofq --keyfile my.key
python -m sof.cli decrypt photo.sofq out.png --keyfile my.key
```
Passwords must be at least 12 bytes. Output formats for decryption are PNG/TIFF/BMP. Metadata is not stored.

## Layout
```
sof/
  container.py   v2 full-image container (Argon2id, HKDF, AEAD, key commitment, optional operator stage)
  selective.py   v3 selective container, public_view, leakage attack (block_leakage, strength_matrix)
  problem.py     QUBO / MILP problem, classical baselines (greedy, Lagrangian, SA, GA)
  window.py      window sub-problems and the QAOA simulator (X, XY, CVaR, warm-start mixers)
  allocate.py    window selection (tiles, shifted, random, budget-exchange) and sweeps
  operators.py, data.py, cli.py
tests/           unit tests
experiments/     all experiment and analysis scripts (see below)
results_sel/     selective-protection results (paper v7): sel.json, sel2.json, case.json, leak.json, timing.json, summary.json
results_*/       earlier full-image study (SIPI, Kodak, pooled, built-in images)
```

## Reproducing the paper (v7)
Data are not redistributed. Get the 10 USC-SIPI images (1.1.03, 1.1.10, 1.3.09, 2.1.11, 2.2.15, 2.2.16,
4.1.05, 4.1.06, 6.1.05, 6.1.09; <https://sipi.usc.edu/database/>) and the 24 Kodak images
(kodim01-24; <http://r0k.us/graphics/kodak/>); checksums are in `results_sipi/sipi_sha256.txt` and
`results_kodak/kodak_sha256.txt`.
```bash
export SOF_SIPI=/path/to/sipi SOF_KODAK=/path/to/kodak SOF_RESULTS=results_sel SOF_SEEDS=3
cd experiments
python exp_sel.py        # 204 instances: 34 images x 2 mask families x 3 budgets, all solvers
python exp_sel2.py       # window rule and mixer replication (68 instances)
python exp_case.py       # full-resolution case study (needs kodim17 and kodim04; edit the paths inside)
python exp_leak.py; python exp_timing.py
python analyze_sel.py    # -> results_sel/summary.json
```
Runs checkpoint to `*.part` files and resume after an interruption. About 30 minutes on 2 cores.
Several scripts contain absolute data paths (`/home/claude/...`); edit them for your machine.
The earlier full-image study is reproduced by `experiments/run_all.sh`. `analyze.py` writes figures to `paper/fig`, which is not part of this repository; create that folder or change the path.

## Headline results (34 images, 204 instances)
- Certified optimum (HiGHS MILP, max 0.07 s) leaks **14.6 %** of the sensitive content; fully encrypting the
  most sensitive blocks first leaks 25.5 % at the same budget (34/34 images).
- Budget-exchange windows beat tiles, shifted tiles and random windows on 34/34 images; the XY mixer
  beats the penalty mixer. Simulated QAOA ties local search and loses to a Lagrangian heuristic
  (within 0.02 points of optimal).
- Encryption of a 768x512 image: 0.17-0.25 s, dominated by Argon2id (0.14 s); AEAD at most 3 ms.

## Limits (read before using)
- Level 0 and the public low nibbles are public by design; the level map is visible.
- The partial-level strength is measured with one attack family and is not a bound.
- Masks are synthetic apart from two hand-placed case-study boxes.
- Not audited; do not rely on it for real secrets without independent review.
