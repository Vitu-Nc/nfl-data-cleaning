# NFL Play-by-Play: Data Cleaning, Star Schema and Power BI Dashboard

Dataset: NFL Play by Play 2009-2017 (Kaggle, maxhorowitz)

Tools: Python (pandas, numpy) in VS Code with Jupyter, Power BI Desktop, Git and GitHub.

## Cleaning steps
1. Loaded 407,688 rows x 102 columns (27.67% of cells missing)
2. Found most missing values mean "does not apply" (e.g. RunGap on a pass play)
3. Filtered out game events (timeouts, quarter ends): -26,874 rows
4. Filled 5 rare-event text columns with "None"
5. Dropped rows with empty desc or posteam: -54 rows
6. Checked duplicates (0), converted Date to datetime
7. Left EPA, WPA and probability columns as NaN to avoid biasing averages
8. Trimmed to 42 columns for Power BI

## Data model (star schema)
Built in `02_star_schema.ipynb` and modeled in Power BI.

- `fact_plays`: one row per play (380,760 rows), with keys, scores and measures such as EPA and yards gained
- `dim_date`: one row per day from the first game to the last, with NFL season
- `dim_playtype`: play types grouped into categories
- `dim_team`: team codes with a franchise code
- `dim_team` is a role-playing dimension: offense is the active relationship, while defense, home and away are inactive and switched on in DAX with `USERELATIONSHIP`
- 35 raw team codes roll up into 32 franchises, because the Jaguars (JAC/JAX), Rams (STL/LA) and Chargers (SD/LAC) changed codes
- Integrity checks confirm unique keys, no null keys, and that every fact row matches its dimensions

![Star schema](images/star_schema.png)

## Dashboard

### Page 1: Play types and volume
![Dashboard page 1](images/dashboard_page1.png)

### Page 2: EPA by play type and passer
![Dashboard page 2](images/dashboard_page2.png)

### Page 3: EPA by down and quarter
![Dashboard page 3](images/dashboard_page3.png)

## Key findings
- Passes average about 7.2 yards per play and runs about 4.4. Sacks average about -6.5.
- Passes average about +0.14 EPA per play, runs about -0.06.
- Pass plays outnumber run plays every season, and the gap widens slightly over the period.
- Among passers with at least 500 plays, A.Rodgers (0.34) and T.Brady (0.32) have the highest average EPA.
- Average EPA by quarter peaks in Q2 (about 0.078) and is lowest in regular-time Q4 (about 0.027).

## Limitations
- The passer ranking counts every play with that passer, including sacks, and requires at least 500 plays.
- EPA by down and quarter covers Pass and Run plays only. The higher 4th-down average likely reflects situations where teams chose to go for it.
- Quarter 5 is overtime and has far fewer plays, so its negative average is not reliable.
- Player names are text only, so two players sharing an initial and surname would be merged in the passer ranking.

## How to reproduce
1. Download the dataset from Kaggle into a `Data/` folder.
2. Create a virtual environment and run `pip install -r requirements.txt`.
3. Run `practice.ipynb` to produce the cleaned file.
4. Run `02_star_schema.ipynb` to produce the four star schema CSVs.
5. Load the CSVs into Power BI and create the relationships and measures.

### Page 4: Offense vs. defense EPA by franchise (star schema)
![Dashboard page 4](images/dashboard_star_schema.png)
![Detail 1](images/dashboard_star_schema_detail1.png)
![Detail 2](images/dashboard_star_schema_detail2.png)
## Key findings (star schema dashboard)
- League-wide Avg EPA is about 0.00 across scrimmage plays, as expected: one team's offensive gain is another team's defensive loss.
- Offense and defense can be compared per franchise using the role-playing team dimension (Avg EPA vs. Avg EPA Allowed).
- Net EPA (offense minus defense) ranks franchises on one scale. [Add the top and bottom teams here after reading the exact data labels.]
- 35 raw team codes roll up into 32 franchises, so Jaguars, Rams and Chargers appear once across all seasons.

## Limitations of the model
- Player names are text only. The `_ID` columns were dropped, so two players sharing an initial and surname would be merged. This was not checked in the data.
- EPA comes from the dataset's own model and is blank where it did not score a play. Averages skip blanks.
- The page is filtered to scrimmage plays (Pass, Run, Sack, QB Kneel, Spike). Kicking plays are excluded because their EPA is not comparable.
- Avg EPA Allowed reflects the offenses a defense faced, not defensive quality alone.
- The 2017 season may be partial in this file, so its season-level values should be read with caution. [Confirm by comparing 2017 and 2016 play counts.]
- Only four dimensions were built. Players, penalties and pass/run detail remain as text columns or were left out.
- Franchise grouping uses the current code (JAX, LA, LAC) as the display name.

## What's next
- Add a `dim_player` after checking for duplicate names, or restore the player ID columns.
- Add full team names, divisions and conferences to `dim_team`.
- Add home vs. away and win probability analysis using the inactive team relationships.
- Move the transformation upstream (SQL or a scheduled script) so the dashboard layer stays thin.
- Publish the report to Power BI Service and add row-level checks on key measures.
- [Dashboard report (PDF)](https://github.com/Vitu-Nc/nfl-data-cleaning/raw/main/reports/nfl_dashboard.pdf)
- [Star schema dashboard report (PDF)](https://github.com/Vitu-Nc/nfl-data-cleaning/raw/main/reports/nfl_star_schema_dashboard.pdf)