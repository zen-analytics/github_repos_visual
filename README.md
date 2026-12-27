# GitHub Repos Visualizer

Scripts that query the GitHub Search API and generate
interactive Plotly bar charts of the most-starred Python repositories.


## Setup & Run

```bash
python3 -m pip install -r requirements.txt
python3 python_repos_visual.py
```


## Sample Output

![Most-Starred Python Projects on GitHub](images/chart.png)

*Interactive Plotly bar chart (snapshot captured on Dec 27, 2026). Each
repository name links to its GitHub page, and hovering displays the owner and description.*

Terminal output:
```text
Status code: 200
Complete results: True
```
