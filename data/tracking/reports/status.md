# MySnow SLR tracking status

Generated for 2026-12-23.

## Coverage

- Pilot resorts: 10 (30 forecast points)
- Resorts with a SNOTEL station within 40 km: 7
- Resorts with GHCN paired stations within 40 km: 1 (2 stations)
- SNOTEL daily rows: 2996 across 7 stations
- GHCN daily rows: 758 across 2 stations

## Recent observations (last 3 days)

- SNOTEL 1308:UT:SNTL: latest 2026-12-22
- SNOTEL 1326:CO:SNTL: latest 2026-12-22
- SNOTEL 590:MT:SNTL: latest 2026-12-22
- SNOTEL 689:WY:SNTL: latest 2026-12-22
- SNOTEL 784:CA:SNTL: latest 2026-12-22
- SNOTEL 791:WA:SNTL: latest 2026-12-22
- SNOTEL 909:WA:SNTL: latest 2026-12-22

## Forecast snapshots

- Snapshots stored: 1850 over 31 day(s)
- Models: ecmwf_ifs, gfs_seamless

## Events

- Total events: 234 (2025-10-14 .. 2026-12-22)
- label_quality=direct: 51
- label_quality=weak_snotel_diff: 183
- region continental_mountain: 162
- region pnw_maritime_mountain: 48
- region sierra_maritime_mountain: 24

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
