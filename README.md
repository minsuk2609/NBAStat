# NBAStat

NBAStat is a lightweight Python project that estimates NBA MVP candidates using a simple weighted score built from box score and advanced stats scraped from Basketball Reference.

## Project description
The project includes three standalone scripts:

- `MVPTracker.py` — fetches current MVP race data and prints a ranked table of candidate scores.
- `MVPCompare.py` — prompts for a season year, computes candidate scores for that season, and displays a bar chart of the top results.
- `AllTimeMVP.py` — computes historical MVP-season scores from the all-time winners table and displays a top-results bar chart.

Each script uses a custom weighted formula over points, rebounds, assists, steals, blocks, games played, win shares, and win-share rate.

## Quick start
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib lxml html5lib
```

Run a script:

```bash
python3 MVPTracker.py
python3 MVPCompare.py
python3 AllTimeMVP.py
```

## Notes
- Internet access is required (the scripts scrape Basketball Reference at runtime).
- `MVPCompare.py` and `AllTimeMVP.py` open matplotlib charts (`plt.show()`), so run them in an environment with a display.
