# S2-Music-Dashboard

An interactive Voilà dashboard showing how music has changed over time, built from the Spotify Tracks Dataset.

## Open the dashboard online (Binder)

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/yeslekelsey/S2-Music-Dashboard/main?urlpath=voila%2Frender%2Fdashboard.ipynb)

Click the badge, or open this link:

https://mybinder.org/v2/gh/yeslekelsey/S2-Music-Dashboard/main?urlpath=voila%2Frender%2Fdashboard.ipynb

The first launch after a new commit takes a few minutes while Binder builds the environment. Later launches are faster.
The link opens the dashboard directly in Voilà, so viewers see the page without the code.
To see the notebook with its code instead, use the same link without `?urlpath=...` and open `dashboard.ipynb`.

## Run it on your own computer

```
pip install -r requirements.txt
voila dashboard.ipynb
```

Run these from this folder. The notebook reads `spotify_tracks_with_release.csv` and the fonts in `fonts/` from here.

## Check that it worked

- The page shows the title "How music changed over time" with a word cloud under it.
- Picking a genre or a decade in the title updates every chart and sentence.
- The charts use the Poppins font. If they show a plain font, the `fonts/` folder is missing.

## Files Binder uses

- `requirements.txt`: Python packages to install (including Voilà)
- `runtime.txt`: Python version
- `spotify_tracks_with_release.csv`: the data
- `fonts/`: Poppins font files (open license in `fonts/OFL.txt`)
