# Track Sprint Log

A single-page app that reads Garmin FIT files from track and trainer sessions, finds the sprint efforts, and shows how they change over time.

Everything runs in the browser. Files are not uploaded anywhere, and there is no build step or server.

## Host it on GitHub Pages

1. Create a repository and add `index.html` and this file.
2. In the repository, open Settings, then Pages.
3. Choose "Deploy from a branch", pick `main` and `/ (root)`, and save.

## Workout summary format

Write one line for each block, in the order ridden:

```
2 x rolling 300 on 50x15
2 x late accel 200 on 52x14
3 x flying 200 on 52x14
2 x standing start 125 on 48x15
3 x 15 sec accel on 50x15
2 x 30 sec progressive on 50x15
```

An "accel" with seconds is a trainer effort. Use "late accel" for the track. A distance or length that isn't in the list yet is added as a new type.

Efforts are matched to the lines in order. Lines that start with "warm", "cool", "rest" or "recover" are ignored.

## How results are worked out

- **Rolling and late accel:** timed from the jump, where speed starts to climb, over the set distance. You can move the jump.
- **Flying efforts:** the fastest stretch of the chosen distance. You can move the start line if you know where it was.
- **Standing starts:** timed from the last still sample, with the first acceleration carried back to zero.
- **Trainer accels:** the hardest 15 or 20 seconds, with average power and time to peak power.
- **Trainer progressives:** the hardest 30 seconds, split into thirds to show the build.
- **Power:** best averages over 1, 5, 10, 15 and 30 seconds.
- **Official time:** if you enter one, it is used in place of the estimate.

Garmin devices record once a second at best, so use timing-gate results when you have them. Estimates also depend on a correct wheel size.

## Your data

Sessions are kept in the browser's storage on one device. Use Setup, then Download backup, to keep a copy or move to another device. Don't commit the backup to a public repository unless you are happy for others to see it.
