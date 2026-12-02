<h1 align="center">CTF to mne/raw</h1>

<p align="center">
  Converts MEG CTF data to MNE Raw (fif).
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.634"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.634-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Converts MEG CTF data to MNE Raw (fif).**

Copies the CTF `.ds` folder to a temporary working copy (`mne_bids.copyfiles.copyfile_ctf`), reads it with `mne.io.read_raw_ctf`, detects events with `mne.find_events`, marks strictly flat channels and any user-listed channels as bad, and saves `raw.fif` together with an HTML QC report (`mne.Report`), a PSD plot and a `product.json` summary (channel info, bad channels, channel positions, PSD figure). Use it as the first step to bring CTF MEG recordings into MNE-based brainlife pipelines. It needs a CTF `.ds` recording folder.

| | |
|---|---|
| **Inputs** | `neuro/meg/ctf` |
| **Outputs** | `neuro/meeg/mne/raw` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 16 GB memory · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.634](https://doi.org/10.25663/brainlife.app.634) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `ds` | `neuro/meg/ctf` | yes | CTF MEG `.ds` recording folder to convert. Only the `.ds` folder is read; the datatype's BIDS sidecar files (headshape, channels, coordsystem, events) are not used by the code. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tags `meg`, `ctf`, `converted`) | Converted MNE Raw data (`raw.fif`), with flat and user-listed channels marked in `info['bads']`. |
| `out_figs` | `generic/image/png` | Power spectral density plot of the good channels (`psd.png`). |
| `out_report` | `report/html` | HTML QC report with the raw data summary and channel listing (`report.html`). |

<details>
<summary><b>Parameters</b> (6)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `eog` | string | `None` | Comma-separated EOG channel names. Parsed by the code but not currently applied (no channel types are changed). |
| `ecg` | string | `None` | Comma-separated ECG channel names. Parsed by the code but not currently applied (no channel types are changed). |
| `misc` | string | `None` | Comma-separated channel names to designate as MISC. Parsed by the code but not currently applied (no channel types are changed). |
| `bads` | string | `None` | Comma-separated channel names to mark as bad, in addition to those already marked in the CTF file. Names not found in the data are ignored. |
| `rm_flat` | boolean | `true` (when the key is absent) | Detect strictly flat channels (zero standard deviation) and mark them as bad. A blank value is read as `None` and switches flat-channel detection off. |
| `eeg` | string | `None` | Present in `config.json` and in the brainlife.io registration but not read by `main.py`; it has no effect. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.634](https://doi.org/10.25663/brainlife.app.634), choose the `neuro/meg/ctf` dataset (`ds`) from your project, set the parameters and press **Execute**. The results are saved to your project as `neuro/meeg/mne/raw`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/ctf2mne.git
   cd ctf2mne
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "ds": "/path/to/sub-01_task-example_meg.ds",
       "eog": "",
       "ecg": "",
       "misc": "",
       "bads": "",
       "rm_flat": true
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `eog` | string | `None` | Comma-separated EOG channel names. Parsed by the code but not currently applied (no channel types are changed) |
| `ecg` | string | `None` | Comma-separated ECG channel names. Parsed by the code but not currently applied (no channel types are changed) |
| `misc` | string | `None` | Comma-separated channel names to designate as MISC. Parsed by the code but not currently applied (no channel types are changed) |
| `bads` | string | `None` | Comma-separated channel names to mark as bad, in addition to those already marked in the CTF file. Names not found in the data are ignored |
| `rm_flat` | boolean | `true` (when the key is absent) | Detect strictly flat channels (zero standard deviation) and mark them as bad. A blank value is read as `None` and switches flat-channel detection off |
| `eeg` | string | `None` | Present in `config.json` and in the brainlife.io registration but not read by `main.py`; it has no effect |

A blank value (`""`) is read as `None`. For the string parameters (`eog`, `ecg`, `misc`, `bads`) this means the option is not used. For `rm_flat` the default `true` applies only when the key is absent from `config.json`; a blank value becomes `None` and flat-channel detection is switched off.

## Local Testing

With MNE-Python, mne-bids and matplotlib available in your Python environment, edit `config.json` with your own input and options, then run from the app directory:

```bash
python3 main.py
```

## Technical Details

Before conversion, the app copies the input CTF `.ds` folder to a temporary working copy (via `mne_bids.copyfiles.copyfile_ctf`) so the original input is never modified in place; the temporary copy is removed when the app exits, whether or not conversion succeeds.

Events are detected with `mne.find_events` (`shortest_event=1`) but are not written to a separate output; the trigger channel is kept in `raw.fif`. Channels already marked as bad in the CTF file are preserved and the flat and user-listed channels are added to them (duplicates removed).

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- CTF to mne/raw. brainlife.io App. [doi:10.25663/brainlife.app.634](https://doi.org/10.25663/brainlife.app.634)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
