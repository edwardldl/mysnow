# MySnow SLR tracking status

Generated for 2026-12-17.

## Coverage

- Pilot resorts: 10 (30 forecast points)
- Resorts with a SNOTEL station within 40 km: 7
- Resorts with GHCN paired stations within 40 km: 1 (2 stations)
- SNOTEL daily rows: 2954 across 7 stations
- GHCN daily rows: 0 across 0 stations

## Recent observations (last 3 days)

- SNOTEL 1308:UT:SNTL: latest 2026-12-16
- SNOTEL 1326:CO:SNTL: latest 2026-12-16
- SNOTEL 590:MT:SNTL: latest 2026-12-16
- SNOTEL 689:WY:SNTL: latest 2026-12-16
- SNOTEL 784:CA:SNTL: latest 2026-12-16
- SNOTEL 791:WA:SNTL: latest 2026-12-16
- SNOTEL 909:WA:SNTL: latest 2026-12-16

## Forecast snapshots

- Snapshots stored: 1495 over 25 day(s)
- Models: ecmwf_ifs, gfs_seamless

## Events

- Total events: 173 (2025-10-14 .. 2026-12-16)
- label_quality=weak_snotel_diff: 173
- region continental_mountain: 108
- region pnw_maritime_mountain: 42
- region sierra_maritime_mountain: 23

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
