\# Ghost Defender



An AI system that finds defensive positioning mistakes in football and shows where a defender should have been (the "ghost").



\## What it does

1\. Loads player tracking data (25 frames per second) and converts it to meters

2\. Computes each player's velocity

3\. Builds a pitch-control model: which team controls each spot on the pitch

4\. Computes a threat score R(s) for each moment

5\. For each defender, searches nearby positions to find the one that lowers the threat the most



\## Data

Uses the free Metrica Sports sample data: https://github.com/metrica-sports/sample-data

Download it and put `Sample\_Game\_1` and `Sample\_Game\_2` inside a `data/` folder.



\## Run

pip install pandas numpy matplotlib mplsoccer jupyter

jupyter notebook ghost\_defender.ipynb

