Fetch items all have a fetcher, whether you write it or use a built-in fetcher from vizlab. Fetchers must implement methods for both `fetch` and `fetchTimestamp`. `fetch` does the work of actually downloading or creating a dataset. `fetchTimestamp` facilitates big data pulls from remote locations: to save time, these downloads should only be done as often as the remote dataset is changed, so we represent the local data status with a timestamp file, and we check the remote timestamp for changes (with `fetchTimestamp`) before bothering to re-fetch the data (with `fetch`).

`fetch` gets called if:
* the data file is missing OR
* the timestamp file is missing OR
* the timestamp file is newer than the data file OR
* other dependencies or code for the `fetch` have changed

Here are scenarios and vizlab behaviors for an example viz item with `id: cars-data` and `fetcher: cars`. The functions `fetch.cars` and `fetchTimestamp.cars` are implemented in cars.R.

| timetolive | local timestamp | remote timestamp | code timestamp | on `make -f vizlab/make/fetch.make cars-data` | 
| --- | --- | --- | --- | --- |
| _any_ | _missing_ | _any_ | _any_ | downloads cars.csv |
| "0 secs" | 9 am | 8 am | 7 am | checks remote, no download |
| "0 secs" | 9 am | 10 am | 7 am | checks remote, downloads cars.csv |
| "0 secs" | 9 am | 8 am | 11 am | checks remote (avoidable?), downloads cars.csv |
| "30 mins" | 9 am | 8 am | 7 am | checks remote, no download |
| "Inf days" | 9 am | 8 am | 7 am | no check, no download |
| "Inf days" | 9 am | 8 am | 11 am | no check, downloads cars.csv |

### Column definitions:

- timetolive = preference for this viz item in preferences.yaml in the `timetolive` block (default of "0 secs"): how long should we wait since the last download before checking the timestamp again?
- local timestamp = timestamp on your computer's copy of cache/fetch/cars-data.csv (if `fetchTimestamp: false`) or timestamp on your computer's copy of vizlab/make/timestamps/cars-data (if `fetchTimestamp: true`). The two timestamps will be nearly identical at all times, so lumping in one column. '[missing]' if the data file doesn't exist.
- remote timestamp = The `dateUploaded` of the file on ScienceBase. If this value differs from the _contents_ of vizlab/make/timestamps/cars-data, when `fetchTimestamp: true` and assuming fetchTimestamp.sciencebase is implemented correctly, then vizlab/make/timestamps/cars-datawill be updated and that will cause your computer to download the modified data to cache/fetch/cars-data.csv.
- code timestamp = The maximum (latest) timestamp on cache/config/cars-data.rds and scripts/fetch/cars.R, where cache/config/cars-data.rds is updated if the viz.yaml block for `cars-data` is edited
- on `make -f vizlab/make/fetch.make cars-data` = what happens when you call `make -f vizlab/make/fetch.make cars-data` (after calling `createMakefile()` or `make fetch`)

