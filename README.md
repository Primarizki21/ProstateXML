# ProstateXML

EDA and ML pipeline for the **ProstateX** dataset (Prostate MRI DICOM) targeting
**clinically significant prostate cancer** (csPCa, Gleason ≥ 7) classification.

## Status
- [x] Exploratory Data Analysis (EDA)
- [ ] Modeling (planned)

## Dataset
- **Source**: TCIA — ProstateX (Prostate MRI DICOM)
- **Patients**: 346 (204 labeled for csPCa classification)
- **Series**: 18,321
- **Modality**: MR (multi-parametric MRI)
- **Body part**: PROSTATE
- **Labels**: `ClinSig` (binary) — clinically significant cancer vs not

## Stack
Python 3.12 · Jupyter · pandas · numpy · matplotlib · seaborn · pydicom ·
scikit-learn (planned) · PyTorch (planned)

## Project Structure

```
ProstateXML/
├── eda_prostatex.ipynb         # Main EDA notebook (44 cells, 10 sections)
├── README.md                   # This file
├── pyproject.toml              # Python project config (uv-managed)
├── .gitignore                  # Ignores data/, labels/, .venv/, AGENTS.md
│
├── data/                       # (gitignored) Dataset
│   ├── metadata/
│   │   └── metadata.csv        # Manifest: 18,321 DICOM series × 9 cols
│   ├── prostatex/              # 346 patients, ~302K .dcm files
│   │   └── ProstateX-XXXX/
│   │       └── <series_id>/
│   │           └── <instance_id>/
│   │               └── *.dcm
│   └── labels/                 # (gitignored) TCIA lesion labels
│       └── ProstateX-TrainingLesionInformationv2/
│           ├── ProstateX-Findings-Train.csv      # 330 lesion labels
│           ├── ProstateX-Images-Train.csv       # Series mapping
│           └── ProstateX-DataInfo-Train.docx
│
├── .venv/                      # (gitignored) Python virtual environment
└── AGENTS.md                   # (gitignored) Personal AI agent context
```

### Data Flow

```mermaid
graph LR
    A[metadata.csv<br/>18,321 series] --> C[EDA Notebook]
    B[prostatex/<br/>346 patients] --> C
    D[labels/<br/>330 findings] --> C
    C --> E[Stats &<br/>Visualizations]
    C --> F[csPCa Analysis<br/>ClinSig]
```

### Key Files

| File | Purpose |
|---|---|
| `eda_prostatex.ipynb` | Main notebook: setup, metadata, DICOM, labels |
| `data/metadata/metadata.csv` | Manifest of 18,321 DICOM series |
| `data/labels/.../ProstateX-Findings-Train.csv` | Lesion labels with `ClinSig` (binary csPCa) |

### Notebook Sections

1. **Setup & Configuration** — smart path resolver (Kaggle + local)
2. **Load Metadata** — CSV + S5cmdManifestPath normalization
3. **Data Quality** — missing values, duplicates, status
4. **File Size** — distribution analysis
5. **Hierarchy** — patient/study/series structure
6. **DICOM Headers** — sample 2,500 series, parse tags
7. **MRI Acquisition** — sequence types, scanner, parameters
8. **Image Visualization** — slice montages, sequence grids, histograms
9. **Summary** — key statistics
10. **Label Analysis** — csPCa distribution, prostate zones, train/test split

## License
TBD
