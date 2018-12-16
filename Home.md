[Done](Done)

# TODO

---
## tech

- n/a -version and in usage - could cause issues with cli, especially installed globally

- [x] review: check are all thens followed by catch

- [ ] ? try reduce install size (pkg size is ok) - rollup can bundle all except Google, sharp

- [ ] ? merge greenkeeper branches, re-yarn

- [ ] add dead code tslint - also in tslint ban, tslint-folders
https://eslint.org/docs/rules/no-unused-vars

- [ ] ?reduce dependencies by relying on rollup - but could be fragile, hard to test...

- [ ] (BREAKING CHANGE) use same ENV var for the Vision API as the GeoCoding - then is simpler to setup

- [x] hide/move detailed output -verbose via IOutputter
- n/a ~~to logfile - log4net like auto new files per day~~

- [ ] try move to `exif-reader` as is MIT - see https://github.com/lovell/sharp

- [ ] try yargs parser

- [ ] ? try snyk - vulnerability scanner
https://snyk.io/test/github/inversify/InversifyJS

- [ ] ? use moment.js for the 'next date', 'date range' handling ? (CSV)

- [ ] ? fork the starter kit for future use

---
## unit tests

- [ ] add more unit tests

- [ ] unit test getting props of dir images (the API used as a library)

- [ ] mock out the moving
- [ ] mock out the vision API
- [ ] mock out the geo API

- [ ] re-enable the code coverage in package.json - see coveragePathIgnorePatterns - 80% good enough
- [ ] add back the coveralls badge (see commit of 5 Dec 2018)

---
## features

- [x] release geoCoding

- [x] add -replaceOnMove to control overwriting

- [x] readme - add 'Why?' section just after badges

- [x] add width height (px) - use `https://www.npmjs.com/package/image-size`

- [ ] add -parallel for performance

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
## image quality filter

- separate project! re-use here

[fail] - try poor quality images for labels:
- Google Vision does not support - only negative label seen is 'haze'

- use crop suggestions (or regions) from Google Vision to focus the quality check

- detect out of focus (blurred) images
- detect over exposed
- detect under exposed
- low contrast

- face detection - face out of frame, not horizontal

(see crafting)

---
## add more Vision API results

- [ ] imageProperties
- [ ] landmarkDetection
- [ ] logoDetection
- [ ] ? face detection

---
## future

- [ ] ? combine labels into 'well known' labels
      e.g. building, architecture -> architecture
