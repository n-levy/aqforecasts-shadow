# aqforecasts-shadow

Daily forecasts of two experimental corrections of CAMS-MOS air quality forecasts at European background stations, committed **before** the hours they are for. Author: Nir Levy, Berlin.

**What this is.** Two candidate methods are being tested under an embargoed OSF registration. That test scores forecasts rebuilt later from archived inputs. This repository is extra evidence that such forecasts could be issued in time. **It is not the registered analysis, and nothing here is scored.**

## Files

- `forecasts/YYYY/MM/YYYY-MM-DD.csv.gz`: `station_id`, `pollutant`, `slot`, `valid_time` (UTC), `candidate_1`, `candidate_2` (µg/m³), `in_metadata_table` (false: the point is not in the project's frozen station table; such points are kept and marked).
- `manifests/YYYY-MM-DD.json`: SHA-256 of the forecast file and of every daily input, row counts, first valid time per slot. `.ots` is the OpenTimestamps proof, `.complete.ots` the completed proof, added later.
- Slots, for the 00 UTC issue of day D: A = D 16:00, C = D+1 00:00, B = D+1 16:00, D = D+2 00:00 UTC.
- PR30, the contender of [aqforecasts.com](https://aqforecasts.com), is not in these files. It can be joined from `data.aqforecasts.com` once released (day D+4).

## Which candidate is which

A private key file assigns the two names to the two methods, for the whole period. It holds a long random string, so the assignment can't be guessed from the hash. It will be published with the registration.

SHA-256 of the key file: `77f564e3d6e4703d23dfb187d5a2cbb434260d121a8d612aff77c4cccfa39bd9`

## How to check a day

1. **Time.** The OpenTimestamps proof of the manifest is the strongest evidence of when the forecasts existed, because the author can set the date of a git commit. The commit and the workflow run support it. A slot committed after its valid time counts as late. A missed day is never filled in, and a committed day is never rewritten.
2. **Inputs.** The hashes of the CAMS-MOS and CAMS ensemble input files also stand in the public lock manifest of `aqforecasts-pipeline` (branch `records`). Those files are released on day D+4 at `data.aqforecasts.com`.

## Limits

- **Private parts.** The code is not public while the registration is embargoed; its hash is in every manifest. So is the hash of the index of the private data history. That history contains EEA observations, which this project does not republish.
- **Observations differ slightly from the later rebuild.** The daily pipeline's copies contain about 1–4% more rows for PM and NO2 (0.1% for O3), and EEA revises values later. November and December 2026 also come from the pipeline's copies.
- **Expected agreement with the rebuild (descriptive, fixed before the first forecast).** On identical input rows: no difference for one candidate, at most 10⁻⁶ µg/m³ for the other. On the later observations, per slot, pollutant and day: for one candidate the median difference is within 0.3 and 99% are within 2 µg/m³; for the other, within 0.01 and 0.1 µg/m³. The key file says which limits belong to which candidate. There is no limit for single stations; the largest difference is reported. Days outside these limits are listed and explained, never removed.
- Contains modified Copernicus Atmosphere Monitoring Service information 2026–2027. Neither the European Commission nor ECMWF is responsible for its use.

Data: CC BY 4.0. Workflow: MIT.
