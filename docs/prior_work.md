# Prior work: Flame Nebula (NASA Space Apps 2026)

On 14–15 November 2026 I took part in the NASA Space Apps hackathon with team Flame Nebula. Our challenge was *Harmonization of MODIS and VIIRS Hot Spots*. We built a web app that shows a burning-activity calendar for Italy from NASA FIRMS satellite fire data.

Team repository: https://github.com/OleksandrPodynihlazov/Flame-Nebula

## My part in the hackathon

- Year selector and MODIS/VIIRS sensor toggle in the frontend
- Region search with region outlines on the map (PR #44)

## What this project reuses

Knowledge, not code:

- where the FIRMS yearly country files live and that they need no API key
- what the columns mean (`type` codes, MODIS confidence 0–100, `acq_time` as an `HHMM` string)
- that the Italy files also contain Etna and Stromboli (volcano detections, `type = 1`), so `type = 0` must be filtered for vegetation fires

No code from the team repository is copied here. The hackathon work was done by the whole team.

## What is new in CA2

The hackathon described past fires. CA2 asks a prediction question: will a given area have fire activity next month? The problem framing, data preparation, model, evaluation and all notebook code are new and individual.

I originally proposed a car recommendation system for CA2. In late November I switched to this topic on my lecturer's suggestion, because the car project had stalled at data collection.
