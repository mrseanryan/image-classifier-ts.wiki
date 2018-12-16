[Home](Home)

# Done

- [x] make a done page

## tech

- [x] fix the npm package! (was OK just needed a note)

- [x] migrate old code to this repo

- [x] add tslint rules from ban-snippets

- [x] migrate JS to TS

- [x] fix the github pages - only seems to have updated once - but IS re-generating locally ...

- [x] pub on github (new repo so has no keys)

- [x] !! Fix tests - see below 

- [x] rebase greenkeeper branch, merge

- [x] git push hook - npm test:prod

- [x] extract out funs from imgCsfr

- [x] extract file moving to imgClsfrAndMover

- [x] use await so that final report is AFTER all files/moving done

- n/a -version and in usage - could cause issues with cli, especially installed globally

- [x] review: check are all thens followed by catch

---
## Features

- [x] add arg for the output path format: {topLabel}/{combinedLabels}--{filename}
- then can remove isMovingToDir

- [x] date -> year folder
- [x] up output path format: {year}/{topLabel}/{combinedLabels}--{filename}

- [x] remove the label filter on nature, fauna as not clear it's an improvement 

- [x] add fileSize (humanize somehow...)

- [x] !! Fixes tests - try to first parse date from filename - momentjs? could be US or UK

- [x] enable reuse by making moving be optional

---
## mobile photos

- [x] extract exif data

- n/a ~~add option pathToLocationsCsv=x then camera photos can make use of locations from mobile~~
- path defaults to imgDir/x.csv

### BEGIN geo

- [x] make geo api optional - else is breaking change!

- manual CSV file is separate. So auto files are x.*auto*.csv 

- [x] 2-pass: 1. extract locations, 2. classify (use files to co-ordinate which allows user input)

1. extract locations:
for each file that has geo:
- reverse lookup via [Google Cloud API](https://developers.google.com/maps/documentation/geocoding/start)
- city, country
- ~~*create* mapFileNameToLocation.auto.csv file~~
- [x] *create* mapDateToLocation.auto.csv file

file moving:
- [x] for filename location use file mapFilenameToLocation.auto.csv then manual file mapDateToLocation.csv then mapDateToLocation.auto.csv  
- [x] add option locationFormat={city}({country})
- [x] image no location and filename format has location -> do NOT move the file, as can retry later

- [x] output count of images actually moved

### END geo

- [x] up output path format: {year}/{location}/{topLabel}/{combinedLabels}--{filename}

---

- [x] release geoCoding

- [x] add -replaceOnMove to control overwriting

- [x] readme - add 'Why?' section just after badges

- [x] add width height (px) - use `https://www.npmjs.com/package/image-size`

---
## [done] improve cli

- [x] itest/cliTestHarness to test consumption as cli

- n/a rename main.js to cli.js

- [x] look other repos?

- n/a set coverage to low, rollup to ?lib.js - but NOT include cli.js since want to expose as library

- [x] add bin so is simpler to execute - just a folder like dist? - ref `https://github.com/image-size/image-size`

https://medium.com/netscape/a-guide-to-create-a-nodejs-command-line-package-c2166ad0452e

- [x] global install -g

---
## [done] test, expose as library

- need d files, entry point:
ns ImageClassifierTs.processDirectory: p<Result[]>
.processImagePath: p<Result>
- just use `DirectoryProcessor` ?

- [x] itest/libraryTestHarness to test consumption as library
- get-images-by-label <dir> <labels>
where labels is like: <label1,label2>

---
