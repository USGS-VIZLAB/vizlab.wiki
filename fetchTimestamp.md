Fetch items all have a fetcher, whether you write it or use a built-in fetcher from vizlab. Fetchers must implement methods for both `fetch` and `fetchTimestamp`. `fetch` does the work of actually downloading or creating a dataset. `fetchTimestamp` facilitates big data pulls from remote locations: to save time, these downloads should only be done as often as the remote dataset is changed, so we represent the local data status with a timestamp file, and we check the remote timestamp for changes (with `fetchTimestamp`) before bothering to re-fetch the data (with `fetch`).

| Goal | Set fetcher | Set timetolive |
| --- | --- | --- |
| Only fetch/create once, ever (option 1) | Exactly `alwaysCurrent` (similar functions won't work as well) | Anything |
| Only fetch/create once, ever (option 2) | Anything at all | `Inf days` |
| --- | --- | --- |
| --- | --- | --- |

Here's how `vizmake` decides whether to [re]fetch a fetch item:

![](https://github.com/aappling-usgs/vizlab/raw/refetch_docs/timestamp_tree.png)