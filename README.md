# NASA TESS M-Dwarf Transit Survey — Southern CVZ M-dwarfs (Batch 3/5) (`TSK-VRNZCE3Z`)

- **Manifest**: `batch-3.csv` (`202` targets: `200` unmined M-dwarfs + `2` blind canary planet hosts)
- **MAST Coverage**: `202 / 202` targets fetched (`0` failed/no-data), `2183` total target-sectors stitched
- **Blind Canaries Recovered**: `2 / 2` stars (`2` confirmed TESS TOI planets)
- **Novel Uncataloged (`not_listed`) Candidates**: `8` vetted candidates (`SNR >= 7.0`) with 4-panel vetting plots in `vetting_plots/`

## Recovered Blind Canaries (`known_toi`)

| Candidate ID | TIC ID | TOI / Planet | Period (d) | Epoch (BTJD) | Duration (h) | Depth (ppm) | SNR | Radius (R⊕) |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `TESS-B3-TIC154220877-01` | `154220877` | TOI-5616.01 (TOI-5616 b) | 2.002703 | 3341.53926 | 1.578 | 25076.5 | 17.86 | 10.329 |
| `TESS-B3-TIC20182780-01` | `20182780` | TOI-3984.01 (TOI-3984 A b) | 4.353339 | 2667.13643 | 2.209 | 25601.5 | 40.49 | 7.803 |

## Vetted Uncataloged Candidates (`not_listed`)

| Candidate ID | TIC ID | Type | Period (d) | Epoch (BTJD) | Dur (h) | Depth (ppm) | SNR | Rp (R⊕) | Odd-Even σ | Centroid (") | FPP | NFPP |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `TESS-B3-TIC31814653-01` | `31814653` | `periodic` | 0.62108 | 2963.1028 | 2.74 | 3408 | 10.56 | 1.36 | 0.62 | 0.34 | 0.0064 | 0.0024 |
| `TESS-B3-TIC31798493-01` | `31798493` | `periodic` | 0.72585 | 3014.7506 | 2.65 | 10946 | 9.43 | 2.35 | 0.03 | 0.34 | 0.0037 | 0.0003 |
| `TESS-B3-TIC31944694-01` | `31944694` | `periodic` | 0.43615 | 1325.6154 | 2.59 | 5939 | 57.41 | 2.05 | 0.92 | 0.34 | 0.0015 | 0.0003 |
| `TESS-B3-TIC280864565-01` | `280864565` | `periodic` | 1.09079 | 1325.9427 | 2.59 | 1714 | 17.12 | 1.33 | 0.61 | 0.34 | 0.0153 | 0.0128 |
| `TESS-B3-TIC280864594-01` | `280864594` | `periodic` | 3.15447 | 1327.2786 | 1.84 | 5414 | 15.08 | 2.14 | 0.16 | 0.34 | 0.0026 | 0.0003 |
| `TESS-B3-TIC31675731-01` | `31675731` | `periodic` | 7.03182 | 1332.2348 | 1.08 | 10074 | 14.58 | 3.95 | 1.85 | 0.43 | 0.0053 | 0.0003 |
| `TESS-B3-TIC31944434-01` | `31944434` | `periodic` | 0.44951 | 1325.5074 | 2.59 | 1142 | 13.87 | 0.87 | 1.85 | 0.34 | 0.0056 | 0.0003 |
| `TESS-B3-TIC31746464-01` | `31746464` | `periodic` | 5.88934 | 1325.7518 | 1.08 | 5696 | 12.15 | 1.35 | 1.13 | 0.08 | 0.0047 | 0.0003 |

## Reproducibility

```bash
pip install -r requirements.txt
python pipeline.py --manifest batch-3.csv --output candidates.jsonl
```
