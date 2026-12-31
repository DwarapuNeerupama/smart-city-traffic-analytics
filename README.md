# Smart City Traffic Analytics: Manhattan

## The business question

**When and where does Manhattan traffic get bad, and can a city (or a driver) use that to pick a better route out of Manhattan?**

A traffic team can't fix everything at once. They need to know which hours and days to focus on, whether the complaints people file match the real congestion, and whether a simple rule can tell drivers which crossing to take. I built this project in Databricks to answer those three things with NYC Open Data.

<img width="1653" height="777" alt="Screenshot 2026-12-30 201939" src="https://github.com/user-attachments/assets/d0b77d11-a00e-4dcf-80a3-f492762c2c2f" />


## What I found

**When does traffic get bad?**

- **Congestion peaks at 5 pm.** 50.8% of 5 pm hours were congested, and 49% at 4 pm. Early morning (around 5 am) is the quietest.
- **Thursday is the worst day** (26.3% of hours congested) and **Sunday is the best** (14.4%).

<img width="796" height="440" alt="Share of hours congested, by hour of day" src="https://github.com/user-attachments/assets/85c1eb4d-14cb-480c-b4c7-98164ef69f2f" />


<img width="796" height="440" alt="Share of hours congested, by day of week" src="https://github.com/user-attachments/assets/ea98a136-ba68-41dc-a215-68aabe187ac6" />


<img width="796" height="440" alt="When is congestion worst_ (% of hours congested)" src="https://github.com/user-attachments/assets/d681b186-7846-4460-a1c4-ab527757f8bf" />


**Where does it get bad?**

- **Some links are much worse than others.** Of the 14 links, the GWB lower level plaza link has the highest share of congested hours (38.9%), followed by FDR N Catherine Slip to 25th St (30.4%) and the Brooklyn Bridge Manhattan side to FDR N link (29.3%). The least congested are BQE N Atlantic Ave to the Brooklyn Bridge (9.6%), the Queens Midtown Tunnel eastbound (10.8%) and the Battery Tunnel eastbound (11.9%). I'm not sure all of the GWB number is real congestion, because a fixed 70% rule flags more often on links where speed changes a lot.

**Do complaints and collisions match congestion?**

- **Congested hours get more reports.** They had 0.122 complaints per hour compared to 0.079 in normal hours, and 0.023 collisions per hour compared to 0.017.
- **311 complaints don't follow congestion.** Complaints peak around 9 to 10 am, but congestion peaks at 4 to 6 pm. I think this is because complaint timing follows when people report and when police are out, not when traffic is worst.

<img width="796" height="440" alt="311 complaints by hour of day, by theme" src="https://github.com/user-attachments/assets/adac20ff-0fcd-4be3-8035-68b8da166f14" />


**Can this help pick a better route?**

- **A simple crossing recommender beat the "always take one tunnel" habit.** When I tested it on October (data it hadn't seen), it was better than always using the Lincoln Tunnel in 10 of 24 hours, worse in 0, and the same in 14. The average gain in score was +4.4.

<img width="796" height="440" alt="Crossing score by hour of day (higher = better)" src="https://github.com/user-attachments/assets/6177591b-e204-41e9-bf72-a824ee7ddfa8" />


## The data

Four NYC Open Data files, Manhattan only, 1 August to 31 October 2026:

| File | What it is | Rows |
|---|---|---|
| `Traffic_Speeds_Aug_Oct.csv` | Real-time traffic speeds by road link | 668,990 |
| `Motor_Vehicle_Collisions.csv` | Collision reports | 4,037 (4,004 with usable coordinates) |
| `311_complaints.csv` | NYPD 311 complaints about vehicles (88% illegal parking, 12% traffic) | 23,103 (22,884 with usable coordinates) |
| `Street_Centerline.csv` | Street geometry (used to locate the links) | 122,312 |

The raw files are not in this repo (one is almost 300 MB). See `data_sources.md` for the links.

## How I built it

Everything runs in Databricks Free Edition (serverless) with PySpark and SQL. There are four notebooks:

1. **`01 Data Prep`**: cleaned and joined the data.
   - In the speeds file, `STATUS = -101` marks bad sensor readings. Only 256,949 of 668,990 rows (38%) were good, so I kept those only.
   - I matched collisions and complaints to the 14 traffic links by coordinates. I added a point about every 50 m along each link (660 points), then used the nearest point with a 250 m cutoff. That left 667 collisions and 4,827 complaints near a link. About half of all incidents are more than 1 km from any of the 14 links, so they can't be matched to a speed reading.
   - The result is one hourly table of 25,068 rows (link × hour). 449 of those collisions and 2,242 of those complaints ended up in it, because some link-hours have no good speed reading.
2. **`02 Stream Mining`**: finds congested hours.
   - For every link and hour, I compared the speed to the average of the previous 24 hours (a rolling window).
   - If the speed was below 70% of that normal, the hour was flagged congested. About 21% of judged hours were flagged (5,016 of 24,274).
3. **`03 NLP on 311 Complaints`**: groups complaints into themes.
   - The 311 data has only 19 fixed categories and no free text, so I grouped them into four themes with keyword rules: parking rules (8,546), blocked access (8,219), traffic flow (5,519) and vehicle or plate (819).
4. **`04 Route Recommender v2`**: picks the best crossing out of Manhattan for each hour of the day.
   - Score = average speed × (1 − share of hours congested).
   - The three crossings compared are the Battery Tunnel (to Brooklyn), the Queens Midtown Tunnel (to Queens) and the Lincoln Tunnel (to NJ).
   - Scores were built from August and September, then checked on October.

The final tables feed a Databricks AI/BI dashboard.

## Limitations (what I'd be careful about)

- The recommender only covers **three crossings**, and the score uses **speed**, not door-to-door travel time.
- The October test is **one month**. It is a good sign, not proof.
- **10 of the 24 hours are close calls** (the best and second best crossing are less than 3 points apart).
- The 70% congestion threshold was my first guess and I didn't tune it.
- A rolling 24-hour baseline makes the **morning rush harder to detect**, because the previous hours are already slowish.
- 311 complaint timing reflects reporting behaviour, so I wouldn't read it as a direct measure of congestion.
- One link (4616340) showed speeds of only 2.9 to 5.6 mph in every hour, so I treated it as a probable data problem and left it out of the recommender.
- Only 38% of the speed readings were usable.

## Tools

Databricks (Free Edition), PySpark, pandas, SQL, Unity Catalog, Databricks AI/BI dashboards.

## Repo structure

```
smart-city-traffic-analytics/
├── README.md
├── data_sources.md
├── notebooks/
│   ├── 01_Data_Prep.ipynb
│   ├── 02_Stream_Mining.ipynb
│   ├── 03_NLP_on_311_Complaints.ipynb
│   └── 04_Route_Recommender_v2.ipynb
└── images/
    ├── dashboard_overview.png
    ├── congestion_by_hour.png
    ├── congestion_by_day.png
    ├── heatmap.png
    ├── complaints_by_theme.png
    └── crossing_scores.png
```

## What I'd do next

- Add more crossings and bridges, and use travel time instead of speed.
- Tune the congestion threshold instead of using 70% as a guess.
- Test the recommender on more months.
