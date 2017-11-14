# Overview

Fetch items all have a `fetch` method, whether you write it or use a built-in fetcher from vizlab. The `fetch` method is specified by the `fetcher` argument in the viz.yaml, and it does the work of actually downloading or creating a dataset. 

Because it's time consuming to fetch data during every build, `vizmake()` skips the fetch when possible. Files are always fetched the first time (to create them) or if their dependencies or arguments in the viz.yaml change. Beyond those basic remake-type controls, we use two further controls to limit unnecessary fetching:

* `fetchTimestamp` - The `fetchTimestamp` concept was motivated by datasets that must be fetched from remote data sources, though now we use it for all fetch items (nearly all, anyway - details later). We usually only want to download downloads as often as the remote dataset is changed, so we represent the remote data status with a local timestamp file, and `fetchTimestamp` is used to query the remote data source for changes in the timestamp. If the remote data haven't changed (as measured by whether the timestamp has changed), we don't bother refetching the data. If they have changed, we refetch. The `fetchTimestamp` method for a viz item is specified by the same viz.yaml argument, `fetcher`, that determines the item's `fetch` method. In other words, every `fetcher` has both a `fetch` method and a `fetchTimestamp` method.

* `timetolive` - We can further avoid querying a remote source too often by setting the fetch item's `timetolive` to some positive time interval, which causes `vizmake` to wait until that interval has passed until fetching the timestamp, let alone the file.

# Common needs and solutions

Here's how to set up your `fetcher` and `timetolive` preference to achieve some common goals:

| Desired behavior when `vizmake` is called | Example use case | Set `fetchTimestamp` as | Set `timetolive` to |
| --- | --- | --- | --- |
| Only fetch/create once ever (option 1) | Local function result, no remote data | `fetchTimestamp.myfetcher <- alwaysCurrent` (exactly this code line) | Anything |
| Only fetch/create once ever (option 2) | Remote file that will never change | `fetchTimestamp.myfetcher <- [any function]` | `Inf days` |
| Fetch every time | Small dataset updated remotely every 2 hours | `fetchTimestamp.myfetcher <- neverCurrent` | `0 secs` (or omit) |
| Fetch if >=3 hours have elapsed since last fetch | Big dataset updated remotely every 5 minutes | `fetchTimestamp.myfetcher <- neverCurrent` | `3 hours` |
| Fetch from ScienceBase only if the file on SB changed | SB file that colleagues will update periodically | `fetcher: sciencebase` in viz.yaml | `0 secs` (or omit) |
| Fetch from URL only if the remote header's "last-modified" value has changed | Single file at URL | `fetcher: url` in viz.yaml | `0 secs` (or omit) |
| Fetch from URL with complex structure or no "last-modified" | Complex precip shapefiles, `dataRetrieval` query | `fetchTimestamp.myfetcher <- [custom method]` | Up to you |

# timetolive and preferences.yaml

Your `timetolive` settings live in an optional, local file named preferences.yaml. If you create this file, format it like this:
```yaml
timetolive:
  never_current: 3 hours
  cuyahoga: 1 secs
  iris: 2 days
```
Don't git commit this file - it may need to be different on other computers or the Jenkins machine. If a fetch item listed in the viz.yaml is missing from this preferences.yaml file (or if preferences.yaml doesn't exist), the `timetolive` for that file will be `0 secs`.

# Behind the scenes

Here's how `vizmake` decides whether to [re]fetch a fetch item:

![](https://github.com/aappling-usgs/vizlab/raw/refetch_docs/timestamp_tree.png)