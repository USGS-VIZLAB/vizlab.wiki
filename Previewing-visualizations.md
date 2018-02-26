One way to view locally, from R console:
```r
servr::httd('target')
```

Another, from a shell using Python 2:
```bash
cd target
python -m SimpleHTTPServer
```

For Python 3, you might be able to do this:
```bash
cd target
python3 -m http.server
```
but we haven't had much success with this so far.