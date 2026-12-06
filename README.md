# European Football — Final Group Project

A cohesive SQL and Python analysis combining selected work from Homework 3 and Homework 4 for MSMA329 Data Management.

## Project files

| File | Purpose |
|---|---|
| [Final_Project_European_Football.ipynb](Final_Project_European_Football.ipynb) | Main graded deliverable: data description, validation, selected SQL queries and visible results, Python code, and rendered plots. |
| [dashboard.html](dashboard.html) | Optional, self-contained interactive dashboard with in-page navigation, season and league slicers, hover details, and a SQL explorer. |
| [soccer.sqlite.zip](soccer.sqlite.zip) | Course database archive used by the notebook. The notebook reads this archive directly and extracts a temporary working copy if needed. |
| [requirements.txt](requirements.txt) | Python packages needed to run the notebook. |
| [README.html](README.html) | Browser copy of this README. |

## Open the dashboard

Download `dashboard.html` and open the local file in a browser. The sidebar switches between distinct analysis views; filters update the charts in each view. The file is self-contained and works offline.

## Run the notebook

Keep the notebook and database ZIP in the same folder. From the project folder, run these commands with Python 3.10 or newer.

```bash
python3 -m pip install -r requirements.txt
python3 -m jupyterlab
```

Open **Final_Project_European_Football.ipynb** and choose **Restart Kernel and Run All Cells**.

The notebook opens SQLite read-only and creates a temporary view for valid fixtures. The database ZIP is about 32 MB; its extracted file is about 299 MB. Saved outputs are included so the analysis can also be reviewed without rerunning it.

<!-- Add the relevant shareable conversation links before publishing. -->

## Contributors

- Levon Gevorgyan
- Meri Gasparyan
- Armine Hakobyan
- Hasmik Vardanyan

## Notes on interpretation

The database covers July 2008 through May 2016. Findings are descriptive. Bookmaker calibration uses fixtures with valid odds from nine leagues. Player age-group summaries use each player's latest complete snapshot in 2015 and describe the game's rating system.
