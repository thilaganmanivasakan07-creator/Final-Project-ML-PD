# Preprocessed 5-second speech segments (IPVS, MDVR-KCL, pooled)

This folder holds the preprocessed audio used for the machine learning experiments in the accompanying manuscript. It contains 2,911 five-second segments from 77 subjects (38 healthy controls, 39 people with Parkinson's disease), already divided into subject-disjoint training, validation and test partitions.

## Folder layout

```
DATASET_PREPROCESSED/
├── IPVS/                    Italian corpus only            (44 subjects, 2,552 segments)
├── MDVR-KCL/                English corpus only            (33 subjects,   359 segments)
└── Pooled_IPVS_MDVR-KCL/    both corpora together          (77 subjects, 2,911 segments)
    ├── train/  HC/  PD/
    ├── val/    HC/  PD/
    ├── test/   HC/  PD/
    ├── metadata.csv         one row per segment
    └── subjects.csv         one row per subject
```

Each of the three folders has the same structure. The pooled folder is the union of the other two. The same segment has the same file name and the same `subject_id` in every folder, and stays in the same partition. The partitions were drawn per corpus and per diagnosis first, and the two corpora were pooled afterwards. The IPVS and MDVR-KCL partitions are therefore exactly the corpus-specific subsets of the pooled partitions.

## Audio format

All files are WAV, 16-bit PCM, mono, 16 kHz, exactly 5.0 s long (80,000 samples).

## Counts

| View | Partition | HC segments | PD segments | HC subjects | PD subjects |
|---|---|---:|---:|---:|---:|
| Pooled | train | 743 | 1,255 | 26 | 27 |
| Pooled | val | 132 | 308 | 6 | 6 |
| Pooled | test | 178 | 295 | 6 | 6 |
| IPVS | train | 600 | 1,168 | 13 | 17 |
| IPVS | val | 102 | 274 | 3 | 4 |
| IPVS | test | 133 | 275 | 3 | 4 |
| MDVR-KCL | train | 143 | 87 | 13 | 10 |
| MDVR-KCL | val | 30 | 34 | 3 | 2 |
| MDVR-KCL | test | 45 | 20 | 3 | 2 |

Segment counts differ between subjects because recordings and speaking time differ. The partitions are not resampled or balanced; the experiments handle class imbalance with class weights.

## Metadata columns

`metadata.csv`

| Column | Meaning |
|---|---|
| `filename` | segment file name |
| `path` | path relative to this view's folder, e.g. `train/HC/<filename>` |
| `subject_id` | pseudonymous subject identifier (see below) |
| `corpus` | `IPVS` or `MDVR-KCL` |
| `label` | `HC` (healthy control) or `PD` (Parkinson's disease) |
| `label_id` | 0 = HC, 1 = PD |
| `split` | `train`, `val` or `test` |

`subjects.csv` lists each subject with its corpus, label, partition and number of segments.

**Subject identifiers.**
- MDVR-KCL subjects keep the anonymous ID of the public release (e.g. `MDVR-KCL_PD_ID02`).
- IPVS subjects are numbered within each diagnostic group (e.g. `IPVS_PD_07`). The identities were audited before partitioning:
  - repeat sessions of one person stored under two acquisition cohorts of the public release were merged into one subject;
  - different people who share the same displayed name were kept apart.

  All segments of a subject are in a single partition. Use `subject_id`, not the file name, to group segments by subject (for example for subject-level voting or grouped cross-validation).

**File names.** Segment names keep the original recording name of the public release followed by `_segNNN`, so each segment can be traced back to its source file. IPVS names include the first name and surname initial exactly as they appear in the public IPVS release.

## Preprocessing summary

See Section 3.2 of the manuscript for details.

1. **Source data.**
   - IPVS: the elderly healthy control and Parkinson's disease groups. The young healthy control group was excluded.
   - MDVR-KCL: the spontaneous dialogue recordings, with examiner speech removed manually.
   - In total, 771 recordings were used (738 IPVS, 33 MDVR-KCL).
2. **Wavelet denoising.** The signal was denoised at its native sampling rate with a db4 discrete wavelet transform (level 2 for IPVS, level 3 for MDVR-KCL). The noise level was estimated by MAD on the finest detail band, and the detail coefficients were soft-thresholded with the universal threshold.
3. **Resampling.** Recordings at 44.1 kHz were resampled to 16 kHz with a polyphase filter (L/M = 160/441). No amplitude normalisation was applied.
4. **Cleaning.**
   - MDVR-KCL: energy-based voice activity detection (30 dB below the maximum frame energy), with the active intervals concatenated in order.
   - IPVS: the first 2.0 s and the last 0.5 s of each recording were trimmed.
5. **Segmentation.** Each recording was cut into non-overlapping 5.0-s windows. Tails shorter than 5.0 s were discarded, with no padding or time-stretching.
6. **Partitioning.** Subjects were split into about 70/15/15 % training/validation/test, stratified by corpus and diagnosis, with random seed 42.

## Sources and licences

Both source corpora are released under the Creative Commons Attribution 4.0 licence (CC BY 4.0). This folder is a derived version of them. Please cite the original datasets when using it.

- G. Dimauro and F. Girardi, "Italian Parkinson's Voice and Speech," IEEE DataPort, 2019, doi: 10.21227/aw6b-tg17.
- G. Dimauro, V. Di Nicola, V. Bevilacqua, D. Caivano and F. Girardi, "Assessment of speech intelligibility in Parkinson's disease using a speech-to-text system," *IEEE Access*, vol. 5, pp. 22199–22208, 2017, doi: 10.1109/ACCESS.2017.2762475.
- H. Jaeger, D. Trivedi and M. Stadtschnitzer, "Mobile Device Voice Recordings at King's College London (MDVR-KCL) from both early and advanced Parkinson's disease patients and healthy controls," Zenodo, 2019, doi: 10.5281/zenodo.2867216.
