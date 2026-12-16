# gtfs_prosper

A small analysis (October 2020), done with Prosper Korah (hence the name): accessibility ratings of Brisbane bus
stops, summarised by bus route and by ABS SA1.

## Question

Each bus stop had been rated Easy / Medium / Hard (or missing) on three accessibility
measures: boarding point, road gradient and cross fall. Which routes, and which
neighbourhoods (SA1s), are served by hard-to-use stops?

## Method

The South East Queensland GTFS feed links routes to trips, trips to stop times, and stop
times to stops. Every distinct route-stop pair is joined to the rated stop file
(`Stops_Meshblocks.csv`, stops already joined to 2016 mesh blocks and SA1/SA2/SA3/SA4),
then the ratings are counted per route and per SA1.

## Outputs

- `output/joined.csv`: one row per route and stop, with ratings and ABS geography.
- `output/route.csv`: counts of each rating per route (`bp_` boarding point, `rg_` road gradient, `cf_` cross fall).
- `output/sa1.csv`: the same counts per SA1.
- Charts on the Pages site: https://dewoller.github.io/gtfs_prosper/

## Data

Raw data is not included. The code expects `data/SEQ_GTFS.zip` and its unzipped text files
in `data/seq/` (TransLink South East Queensland GTFS), and `data/Stops_Meshblocks.csv`
(the rated stops, supplied by the collaborator). `R/get_sa1sa2.R` is an
unfinished helper for a private PostGIS database and is not used.

## Stack and how to rebuild

R, using {drake} (`R/plan.R`, `_drake.R`) to load the GTFS tables and workflowr for the
site in `docs/`. The joins and summaries are in `analysis/index.Rmd`, which writes the CSVs.

    Rscript -e 'drake::r_make()'
    Rscript -e 'workflowr::wflow_build("analysis/index.Rmd")'

## Status

Unmaintained, archived 2026-12.
