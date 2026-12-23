# Mapping Big Ten Fight Songs for DHH Accessibility

A Tableau visualization project analyzing the accessibility of Big Ten university fight songs for Deaf and Hard of Hearing (DHH) individuals. Created for a data visualization competition.

## Background

Fight songs are a core part of college identity, but they are primarily experienced through audio. This project explores how fight songs can be mapped and visualized to create more inclusive experiences for the DHH community. The analysis covers musical attributes like tempo, beats per minute, song duration, and lyrical complexity across all Big Ten schools.

## Dataset

Two CSV files sourced from FiveThirtyEight's college fight song dataset, augmented with accessibility-relevant features:

- `fight-songs.csv`: Original dataset with 65 college fight songs and attributes (BPM, duration, year, fight count, etc.)
- `fight_songs_dhh_tableau.csv`: Enhanced dataset with additional fields for the DHH accessibility analysis

## Visualization

The Tableau workbook (`Mapping Big Ten Fight Songs for DHH Accessibility.twbx`) contains interactive dashboards mapping:

- Tempo and rhythm patterns that translate well to haptic or visual feedback
- Song complexity metrics relevant to sign language interpretation
- Comparative analysis across Big Ten conference schools

## Tech Stack

Tableau, CSV data processing

## License

Code and workbook: MIT. The fight-song data comes from FiveThirtyEight's [data repository](https://github.com/fivethirtyeight/data) (published with [this FiveThirtyEight story](https://projects.fivethirtyeight.com/college-fight-song-lyrics/)) and is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). `fight_songs_dhh_tableau.csv` adds fields to that data.

## Author

Atharva Sathaye

