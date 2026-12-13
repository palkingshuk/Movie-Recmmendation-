# Movie Recommendation

An unfinished movie recommendation project based on the MovieLens `ml-latest-small` dataset. No recommendation model has been built yet.

The `main` branch contains only this README. The work so far is on the [`kingshuk-v0.0.1`](https://github.com/palkingshuk/Movie-Recmmendation-/tree/kingshuk-v0.0.1) branch.

## What is on the `kingshuk-v0.0.1` branch

- `project.ipynb`: data exploration and early feature engineering
- `ratings.csv`, `movies.csv`, `tags.csv`, `links.csv`: the MovieLens data (100,836 ratings of 9,742 movies by 610 users)
- `README.txt`: the original MovieLens description and usage licence

The notebook covers:

- Rating distributions, the most rated movies, and the best rated movies with a minimum number of ratings
- Ratings by genre, by user and by year, and the most common tags
- Filling in missing release years from IMDb with the `cinemagoer` package, and trying the same for missing genres

## Get the code

```bash
git clone -b kingshuk-v0.0.1 https://github.com/palkingshuk/Movie-Recmmendation-.git
cd Movie-Recmmendation-
pip install pandas numpy matplotlib seaborn cinemagoer jupyterlab
jupyter lab project.ipynb
```

## Known limitations

- The notebook reads its data from `ml-latest-small/ml-latest-small/`, but the CSV files are at the root of the branch. Move the files or change the paths. The first cell, which unzips `ml-latest-small.zip`, can be skipped because the zip is not in the repo.
- The notebook does not run from top to bottom. The feature engineering part uses a `release_year` column that no saved cell creates.

## Data credit

The data comes from [MovieLens](https://grouplens.org/datasets/) by GroupLens at the University of Minnesota. See `README.txt` on the branch for the terms of use and the citation.
