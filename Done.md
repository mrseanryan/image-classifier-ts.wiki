[Home](Home)

# Done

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

---
**features**

- [x] add arg for the output path format: {topLabel}/{combinedLabels}--{filename}
- then can remove isMovingToDir

- [x] date -> year folder
- [x] up output path format: {year}/{topLabel}/{combinedLabels}--{filename}

- [x] remove the label filter on nature, fauna as not clear it's an improvement 

- [x] add fileSize (humanize somehow...)

- [x] !! Fixes tests - try to first parse date from filename - momentjs? could be US or UK

- [x] enable reuse by making moving be optional
