# What lead is safe?

**With 5 minutes left in the 4th quarter of an NCAA women's basketball game, how big does a lead have to be before it's safe?**

**Answer: 9 points.** From 2016 to 2025, fewer than 5% of teams that were down 9 or more with 5:00 left came back to win (35,445 games). I tested the answer on the 2026 season, which I didn't use to find it, and it held up.

![Comeback rate by lead size](Charts/safe_lead_chart.png)

## The question

Every coach and fan has asked it late in a close game: is this lead safe yet? I wanted to put a number on it using play-by-play data. The answer helps with decisions like when to rest starters, when to keep pressing, and when a lead is still in danger.

## How I defined it

- **The moment:** the score when the 4th quarter clock hits 5:00 (the last play at or before 5:00).
- **Comeback:** the team that was behind at 5:00 wins the game, overtime included.
- **Safe:** fewer than 5% of trailing teams come back. The safe lead is the smallest lead where it, and every bigger lead, stays under 5%.
- **Enough games:** I only trust a lead size's rate if it has at least 100 games.
- **Seasons:** 2016–2025 to find the answer (2016 is the first season played in quarters), and 2026 saved to test it.

## What I did

1. **Cleaned the data.** I ran six checks and removed every game I couldn't trust: games with no play-by-play, games where the last play doesn't match the official final score, and games with impossible clock readings. 54,719 games became 36,358.
2. **Built one row per game:** the score at 5:00, who was trailing and by how much, and whether they came back. Tied games were dropped, leaving 35,445.
3. **Calculated the comeback rate for every lead size** and found the smallest lead that stays under 5%.
4. **Checked the data gaps.** Only about 27% of 2016–2019 games have play-by-play, so I checked those seasons separately. They gave the same answer.
5. **Tested on 2026.** 8.6% of trailing teams came back in 2026, close to 8.1% in 2016–2025, and the rates lined up lead by lead. Teams down 9 or more came back in only 15 of 3,804 games.

## Results

| Lead at 5:00 | Games | Comebacks | Comeback rate |
|---|---|---|---|
| 6 | 1,574 | 204 | 13.0% |
| 7 | 1,523 | 110 | 7.2% |
| 8 | 1,445 | 78 | 5.4% |
| **9** | **1,419** | **64** | **4.5%** |
| 10 | 1,374 | 38 | 2.8% |
| 11 | 1,300 | 18 | 1.4% |

- The biggest drop is from a 6 point lead (13.0%) to a 7 point lead (7.2%).
- No team came back from more than 17 points down.
- With a stricter 1% cutoff, the safe lead would be 12 points.

![2026 test](Charts/test_2026_chart.png)

## Limits

- **It's based on past data.** Rule changes could shift comeback rates. 2026 is one season of evidence that it still holds.
- **It's an average, not a prediction for one game.** It doesn't know team strength, who has the ball, timeouts, fouls or home court.
- **One moment only.** It only looks at 5:00 left.
- **Coverage gap.** 2016–2019 is a sample of games, not every game, although both eras gave the same answer.

## What I learned

I first built everything on the 2025 season alone. That gave an answer of 11 points, and running all ten seasons turned up data problems one season never showed. With ten seasons the answer was 9. Next time, I'll look over all of the data first to catch problems early, and then build on a smaller piece of it.

## Run it yourself

1. Download the data from the [BTAA Love Data Week 2027 NCAA women's basketball dataset](https://uofi.app.box.com/s/vhbl9evt5aoqyiduq4pkgehm5on9cuaq) (more about the event: [BTAA Love Data Week](https://btaa.org/technology/love-data-week)).
2. Make a `Data` folder in the main project folder and put `games.parquet` and `play_by_play.parquet` in it.
3. Install the packages: `pip install -r requirements.txt`
4. Open `Workbooks/what-lead-is-safe.ipynb` and run all cells. Loading ten seasons of play-by-play (about 12.5 million plays) needs a good amount of memory.

```
what-lead-is-safe/
├── README.md
├── requirements.txt
├── Charts/                       charts saved by the notebook
├── Workbooks/
│   └── what-lead-is-safe.ipynb   the full analysis
└── Data/                         not included, download from the link above
```

**Data:** NCAA women's basketball game results and play-by-play (ESPN), shared through BTAA Love Data Week.
**Tools:** Python, pandas, pyarrow, NumPy, matplotlib, seaborn

## AI disclosure

I used Claude (Anthropic) as a tutor and reviewer. It helped me think through the methodology, explained concepts and errors when I got stuck, reviewed my code, and drafted this README. I wrote all of the code myself. The question, methodology and conclusions are my own.
