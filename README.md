Project Sportan: Best XI from the ICC Men's T20 World Cup 2022

An interactive dashboard that helps pick the best 11 players from the T20 World Cup 2022, using each player's batting and bowling statistics.

Live demo: https://YOUR-SITE-NAME.netlify.app <!-- replace with your Netlify link -->

"We don't know the strengths and weaknesses of our opponents, but give me the best 11 from this planet."

The brief sets two team targets:

The team should score 180 runs on average.
The team should defend 150 runs on average.
What it does
Player Analysis page
One tab per role: Openers, Anchors / Middle order, Finishers, All-rounders, Fast bowlers.
A table shows every player against that role's criteria. Each cell is marked pass (check) or fail (cross).
A criteria filter lets you change any threshold, and the table, trend chart and scatter plot update straight away. A Reset button restores the defaults.
Click player names to select them. The combined strength panel shows their pooled runs, batting average, strike rate, boundary %, wickets, economy and dot-ball %.
A trend chart shows each selected player's runs, strike rate, economy or wickets for every innings.
A scatter plot places every player on two key parameters (for example batting average against strike rate). Players who pass all criteria are highlighted.
Hovering a player's name shows a profile card with their match-by-match batting and bowling.
Final 11 page
Search players and add up to 11 to your team.
Reorder the batting order with the arrow buttons.
Combined team strength compares the side with the 180 and 150 targets and checks for five or more bowling options and a wicketkeeper.
It opens on a preset shortlist of 11 players taken from the project's DAX batting-order list. You can clear it and pick your own.
Role criteria

These come from the project's parameter-scoping sheet. All of them are editable in the dashboard.

Role	Criteria
Openers	Bat avg > 30, strike rate > 140, innings batted > 3, boundary % > 50, batting position < 4
Anchors / Middle order	Bat avg > 40, strike rate > 125, innings batted > 3, avg balls faced > 20, batting position > 2
Finishers	Bat avg > 25, strike rate > 130, innings batted > 3, avg balls faced > 12, batting position > 4, innings bowled > 1
All-rounders	Bat avg > 15, strike rate > 140, innings batted > 2, batting position > 4, innings bowled > 2, economy < 7, bowling strike rate < 20
Fast bowlers	Innings bowled > 4, economy < 7, bowling strike rate < 16, bowling style contains "Fast", bowling avg < 20, dot-ball % > 40

With the default criteria, the dashboard picks out these players:

Openers: Kusal Mendis, Jos Buttler, Alex Hales, Quinton de Kock, Rilee Rossouw
Anchors: Lorcan Tucker, Glenn Phillips, Daryl Mitchell, Virat Kohli, Suryakumar Yadav
Finishers: Sikandar Raza, Curtis Campher, Marcus Stoinis, Glenn Maxwell, Hardik Pandya
All-rounders: Sikandar Raza, Shadab Khan, Rashid Khan, Mitchell Santner
Fast bowlers: Shaheen Shah Afridi, Sam Curran, Anrich Nortje, Tim Southee
Measures used

Definitions follow the project's DAX measures.

Measure	Definition
Batting average	Total runs / innings in which the batter was dismissed
Strike rate	Runs / balls faced x 100
Boundary %	(4s x 4 + 6s x 6) / total runs
Average balls faced	Balls faced / innings batted
Batting position	Average batting position, rounded up
Bowling economy	Runs conceded / overs bowled
Bowling strike rate	Balls bowled / wickets
Bowling average	Runs conceded / wickets
Dot-ball %	Dot balls / balls bowled
Innings bowled	Number of distinct matches bowled in

Overs such as 3.4 are converted to balls (3 x 6 + 4 = 22) before any calculation.

Data
Source: the Codebasics T20 World Cup 2022 practice dataset (45 matches). It has match results, player information, and batting and bowling scorecards.
Cleaning:
A dismissal text field is turned into an out / not-out flag.
Scorecards are joined to matches on a match ID.
Stray characters in names are removed.
Captain markers such as "(c)" are stripped. Some players appear both with and without the marker, and their rows are merged.
In the page: the dashboard embeds a compact per-player, per-match version of the data (about 50 KB). It works without a server or any network calls. Player biographies are not included.
Rough projections on the Final 11 page

These are estimates, not predictions.

Projected runs scored: each batter, in batting order, faces their usual number of balls at their own strike rate, up to 120 balls. Any unused balls are scored at the side's strike rate.
Projected runs conceded: the side's pooled economy over 20 overs.

Both use only this tournament's matches, so small samples can swing them a lot.

Tech
Plain HTML, CSS and JavaScript in a single index.html. No framework, no build step and no external libraries.
Charts are hand-built SVG, with hover tooltips and keyboard-focusable controls.
Dark theme with colours chosen to stay readable for colour-blind viewers. Pass and fail are always shown with an icon as well as colour.
Run it locally
Download index.html.
Open it in any modern browser.

To serve it from a folder instead, run python3 -m http.server in that folder and open http://localhost:8000.

Deploy

The site is hosted on Netlify. To deploy your own copy, drag the folder containing index.html onto https://app.netlify.com/drop.

Limitations
It covers a single tournament, so averages rest on a few innings per player.
A bowler with no wickets has no bowling strike rate or average, so they fail those criteria.
Role criteria are fixed thresholds from the brief. They are a starting point, not a verdict on any player.
Credits
Project brief, dataset and the parameter-scoping and DAX reference sheets: Codebasics. This is an independent learning project, not affiliated with Codebasics or the ICC.
The underlying data and the Codebasics materials remain under their original terms. Check them before reusing or redistributing the data.
Author

Chhaya Rathia
