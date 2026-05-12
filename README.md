# TMDB Movie Final Project

## Project Overview

This project analyzes movie data collected from the TMDb API to explore what makes a movie highly rated. The main goal was to examine whether characteristics such as genre, popularity, vote count, release year, and release timing are associated with higher audience ratings.

## Research Question

Which movie characteristics, such as genre, runtime, popularity, or release year, are most associated with higher audience ratings?

## Data Source

The data came from the TMDb API using the `/discover/movie` endpoint. The project collected movie data across multiple pages and focused on English-language movies with enough audience engagement to make ratings more reliable.

After cleaning, the final dataset used for analysis contained 327 movies.

## Tools Used

- Python
- pandas
- matplotlib
- scipy
- Jupyter Notebook
- TMDb API

## Data Cleaning

The cleaning process included:

- Removing rows missing release dates
- Converting release dates into datetime format
- Parsing genre IDs into readable genre names
- Removing movies with invalid or zero ratings
- Creating a rating bucket to classify movies as High, Mid, or Low rated

## Exploratory Data Analysis

The project explored several patterns in the movie dataset, including:

- Distribution of audience ratings
- Average rating by release year
- Mean audience rating by genre
- Mean audience rating by decade
- Number of movies released per decade
- Number of movies per genre

## Statistical Analysis

The project used statistical analysis to compare movie characteristics with audience ratings.

Key tests included:

- Pearson correlation between popularity and audience rating
- Pearson correlation between log vote count and audience rating
- One-way ANOVA comparing audience ratings across genres

## Key Findings

Genre appeared to be one of the strongest factors related to audience ratings. Drama and Documentary movies generally scored higher, while genres like Horror and Action tended to rate lower.

Vote count had a stronger relationship with rating than popularity did. This suggests that audience engagement may matter more than general buzz.

Popularity alone was not a strong predictor of higher ratings. A movie can be widely viewed or discussed without necessarily being rated highly.

Average ratings also appeared fairly stable across decades, suggesting there was no major evidence of rating inflation or deflation over time.

## Limitations

This project has several limitations:

- The TMDb popular/discover endpoint may introduce selection bias
- Primary genre was used, which may lose multi-genre detail
- Runtime data was limited or unavailable from the selected endpoint
- TMDb's popularity score is proprietary, so its exact formula is not fully transparent

## Conclusion

Genre and audience engagement were the strongest indicators of higher movie ratings in this dataset. Popularity alone did not guarantee that a movie would be highly rated. These findings suggest that highly rated movies are not always the most popular ones, and that audience rating is influenced by multiple factors rather than a single variable.

## Files

- `notebooks/tmdb_movie_analysis.ipynb` — main Python notebook
- `poster/final_project_poster.pdf` — final presentation poster

## Citations

Ramos et al. (2015). Statistical patterns in movie rating behavior. *PLOS ONE*.

Choudhary et al. (2023). Ratings and factors across genres. *SSRN*.

Lash and Zhao (2016). Early predictions of movie success. *arXiv*.

Data-Bishop. Analysis of TMDB Movies Dataset. GitHub.
