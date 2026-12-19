[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001011-blue)](https://doi.org/10.82901/nemar.nm001011)

# BrainSignals Revisited - Models & Data (hypercapnia fNIRS subset)

NEMAR BIDS-NIRS conversion of the **experimental hypercapnia broadband NIRS subset** of Zenodo record `10.5281/zenodo.16776` ("BrainSignals Revisited - Models & Data"; computational model files and non-NIRS systemic signals excluded). Please cite the original release and paper.

## Dataset type: derivative

- The release holds haemoglobin concentration changes from a broadband NIRS system, one value every 3.2 s, not spectra or intensities.
- dataset_description.json therefore says DatasetType "derivative".

## Processing applied before release (as described by the source)

- The release does not describe how the concentration changes were computed from the spectra.
- From the paper (Methods): "Monitoring included broadband NIRS, transcranial Doppler ultrasound-derived flow velocity in the middle cerebral artery, continuous arterial blood pressure, pulse oximetry and end tidal CO2, captured at 125 Hz. Data were low-pass filtered at 0.1 Hz with a 5th-order Butterworth filter and resampled to a uniform 3.2 s sampling interval to match the integration time of the NIRS." Whether the NIRS columns of the `original` files were filtered is not stated.


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the upstream Zenodo record doi:10.5281/zenodo.16776, Creative Commons Attribution 4.0 International).
- Ethics approvals recorded in dataset_description.json: The study was approved by the National Hospital for Neurology and Neurosurgery and Institute of Neurology Research Ethics Committee, study number 04/Q0512/67. All subjects provided written informed consent. (Caldwell et al. 2015, PLOS ONE, doi:10.1371/journal.pone.0126695, Ethics statement; Europe PMC PMC4427507).


## At a glance

- 10 participant(s); 10 SNIRF recording(s) (experimental hypercapnia fNIRS subset of doi:10.5281/zenodo.16776; computational models and systemic signals excluded); task(s): hypercapnia; device (sidecar): UCL Broadband NIRS; sampling 0.3125 Hz (conversion is converted from upstream recordings; details in Conversion below).

## Contents of this copy

- 10 recordings from 10 adult volunteers (release files hx01 ... hx14 in data/hypercapnia/original), one hypercapnia challenge each, about 12 to 19 minutes at one sample per 3.2 s (0.3125 Hz).
- Converted columns: delc_INvar_det<1-4>_HbO2, _HHb and _HbT. The release's other columns (delc_var_*, ox-redCCO, systemic signals) are not included. events.tsv holds the release's `marker` column.
- The Zenodo record is mainly a model repository (BrainSignals model definitions and inputs); only the experimental hypercapnia NIRS tables are converted.

## Channels, optodes and units

- Four detectors (det1 to det4) are named in the release's column headers. They are written as S1_D1 ... S1_D4; S1 is a placeholder for the single light source implied by the column naming, and positions and source-detector distances are not in the release.
- optodes.tsv coordinates are n/a.
- Units: not stated by the release; channels.tsv units are n/a.


## Citation and contact

Caldwell, Matthew. "BrainSignals Revisited - Models & Data". https://doi.org/10.5281/zenodo.16776 (https://zenodo.org/records/16776). This deposit is a converted from upstream recordings BIDS-NIRS conversion of the experimental hypercapnia broadband NIRS subset of that release (computational models and systemic signals excluded).

## Source and licence

- Repository: Zenodo, https://doi.org/10.5281/zenodo.16776 ("BrainSignals Revisited - Models & Data"), creator Matthew Caldwell; snapshot of https://github.com/bcmd/bsrv v1.0
- Licence stated by Zenodo: CC-BY-4.0
- Associated paper: Caldwell M, et al. (2015) BrainSignals Revisited: Simplifying a Computational Model of Cerebral Physiology. PLOS ONE 10(5):e0126695. doi:10.1371/journal.pone.0126695

## Ethics

- "The study was approved by the National Hospital for Neurology and Neurosurgery and Institute of Neurology Research Ethics Committee, study number 04/Q0512/67. All subjects provided written informed consent." (paper, Ethics statement)

## Conversion

- CSV columns were written to SNIRF as processed HbO/HbR/HbT (dataType 99999); values are unchanged.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- No `dataUnit` is stored: the source does not state the unit of the concentration values. A reader that assumes a default unit (MNE-Python assumes mol/l) applies its own assumption.
- All 10 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
