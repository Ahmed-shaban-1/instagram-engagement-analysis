# Instagram Engagement Analysis

Exploratory analysis of an Instagram performance dataset with pandas: what actually moves impressions, likes and follows.

## What the notebook covers

- Loads the dataset and prints the first rows
- Likes against impressions, and comments against likes: scatter plots and correlations
- Follow-through by traffic source: follows divided by impressions from home, hashtags, explore and other, ranked by their mean
- Hashtag count per post, parsed from the caption, and its relationship to impressions
- Top posts by profile visits, and the posts with the highest follow rate (follows ÷ impressions)
- Posts that reached Explore against those that did not, compared on mean likes, impressions and follows
- Correlation between shares, likes, comments and saves
- A pie chart of average reach by traffic source
- Posts that used `#datascience` against those that did not
- Caption length against impressions
- Everything correlated against follows, ranked

## Files

- `instagram-engagement-analysis.ipynb` — the notebook

## Notes

The dataset is loaded from a local path and is not included here, and the cells are saved without outputs. Point the first cell at your own copy of the data and run it from the top.

## Tools

Python, pandas, matplotlib.
