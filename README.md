[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001482-blue)](https://doi.org/10.82901/nemar.nm001482)

# An fNIRS hyperscanning dataset on the modulation of synchrony by social relationship during social touch

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of the `94`-participant (`282` SNIRF runs, `103.2430` hours) social-touch fNIRS hyperscanning dataset from `https://osf.io/sm7yt/` (`doi:10.17605/osf.io/sm7yt`, `CC-BY-4.0`), accompanying *Scientific Data* (`https://doi.org/10.1038/s41597-025-06233-9`).


## Citation

- **Upstream source (`SourceDatasets`):** https://osf.io/sm7yt/
- **Associated publication:** `https://doi.org/10.1038/s41597-025-06233-9`

## Licence and ethics status (2026-12-06)

- **Licence recorded for this deposit:** `CC-BY-4.0` (Distributed under CC-BY-4.0 matching OSF repository 10.17605/osf.io/sm7yt. See `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"This study adhered to the Declaration of Helsinki and received approval from the ethics committee of Henan University (20200702002)."`.

## Dyad Pairing

Each participant label `sub-XXXX1` and `sub-XXXX2` corresponds to the two participants in numbered fNIRS source folder `XXXX` (encoded in `participants.tsv` column `dyad_id` as `dyad-XXXX`).

## Recording Guide

Per the source paper (https://doi.org/10.1038/s41597-025-06233-9), simultaneous dyad recordings are paired via `dyad_id` in `participants.tsv`/`participants.json`, with no-touch, hand-holding, and final resting-state runs distinguished by the BIDS `task-*` and `run-*` labels and `events.tsv` markers.
