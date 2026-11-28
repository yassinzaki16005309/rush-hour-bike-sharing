# Data

Hourly bike-sharing data (UCI Bike Sharing dataset, as provided for the course assignment).

| File | Rows | Notes |
|---|---|---|
| `train.csv` | 10,886 | Labeled; days 1-19 of each month, 2011-2012. Includes target `cnt`. |
| `test.csv` | 574 | Unlabeled; day 20 of each month. |
| `sample_submission.csv` | 574 | Template (`instant,cnt` with `cnt = 0`). |

Columns: `instant, dteday, season, yr, mnth, hr, holiday, weekday, workingday, weathersit,
temp, atemp, hum, windspeed` (+ `cnt` in train). `temp`, `atemp`, `hum`, `windspeed` are
already normalized in the source data.
