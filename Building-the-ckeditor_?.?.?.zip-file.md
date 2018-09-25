1. Delete any previously released ZIPs

2. Build the Release ZIP

**For 3.6.x:**
```
$ bash update-externals.sh #Optional, but it would be best to ensure our externals are up-to-date.
$ cd _dev/releaser
$ rm -rf release
$ bash release.sh
```

**Note:** For Windows, you will need to run _release.bat_

Release files will be in:
```
_dev/releaser/release
```

**For 4.x:**
```
$ cd dev/builder
$ rm -rf release
$ bash build.sh [dev] # dev for uncompressed development version
```

Release files will be in:
```
dev/builder/release
```