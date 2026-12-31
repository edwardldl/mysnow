# MySnow SLR tracking status

Generated for 2026-12-31.

## Coverage

- Pilot resorts: 10 (30 forecast points)
- Resorts with a SNOTEL station within 40 km: 7
- Resorts with GHCN paired stations within 40 km: 1 (2 stations)
- SNOTEL daily rows: 3052 across 7 stations
- GHCN daily rows: 790 across 2 stations

## Recent observations (last 3 days)

- SNOTEL 1308:UT:SNTL: latest 2026-12-30
- SNOTEL 1326:CO:SNTL: latest 2026-12-30
- SNOTEL 590:MT:SNTL: latest 2026-12-30
- SNOTEL 689:WY:SNTL: latest 2026-12-30
- SNOTEL 784:CA:SNTL: latest 2026-12-30
- SNOTEL 791:WA:SNTL: latest 2026-12-30
- SNOTEL 909:WA:SNTL: latest 2026-12-30
- GHCN US1COGN0018: latest 2026-12-28

## Forecast snapshots

- Snapshots stored: 2262 over 38 day(s)
- Models: ecmwf_ifs, gfs_seamless

## Events

- Total events: 246 (2025-10-14 .. 2026-12-30)
- label_quality=direct: 52
- label_quality=weak_snotel_diff: 194
- region continental_mountain: 169
- region pnw_maritime_mountain: 51
- region sierra_maritime_mountain: 26

## Alignment and training

- Trainer rows aligned: 161
- Holdout MAE: Kuchera baseline 9.569 vs candidate 2.528

## Production gates

- modifiersEnabled: False
- regionalBiasEnabled: False
- allowUnvalidatedRegionalArtifact: False
- Tracking artifact status: unvalidated
- Production calibration remains DISABLED. Tracking artifacts are unvalidated
  research candidates; enabling production requires validated holdout evidence
  and a separate, explicit production change.
