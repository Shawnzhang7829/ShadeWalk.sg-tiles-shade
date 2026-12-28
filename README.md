# ShadeWalk.sg-tiles-shade

Raster tiles: tree canopy (5 m) and hourly shade (1 m, 08:00-18:00) for the ShadeWalk.sg web tool (https://shawnzhang7829.github.io/ShadeWalk.sg/).

512 px XYZ tiles: `<layer>/<z>/<x>/<y>.png`; hourly shade at zoom 13-16 (about 1.2 m per pixel at zoom 16), tree canopy at
zoom 13-14 (about 4.8 m per pixel at zoom 14).
This repository holds only the tile files. Code, methods and data sources: https://github.com/Shawnzhang7829/ShadeWalk

## Data use

The data files and map tiles in this repository are published only so that the ShadeWalk.sg web tool can be viewed in a
browser. They have **not** been released as open data. Until the author releases them officially, automated or bulk
downloading, scraping, mirroring, redistribution and use for training AI models are not permitted (see `LICENSE`).
The tree layers shown online are generalised for display (positions offset, heights in classes).
