# Is beating expected goals in the NHL skill or luck?

## Definitions

Expected goals (xG) is defined as the total number of goals a player would be expected to score if they were a league-average player taking the same shots. Each shot a player takes is assigned a probability of going in based on shot location, angle, shot type, game situation, and many more factors. xG is the sum of those probabilities for a given player. “Finishing” is defined as goals minus xG, or how many more or fewer goals a player scored than expected. Positive finishing means scoring above expected, and negative means below. Cole Caufield scored 51 goals in 2025-26 against 33.7 xG, putting his finishing at about +17. “Finishing per xG” is a player's goals divided by their expected goals. It captures how many goals that player scored for every goal the average player was expected to score. A value of 1.5 means that for every goal an average player was expected to score, the given player scored 1.5 goals.

## Data and Filters

The data in this analysis comes from the 2024-25 and 2025-26 NHL regular seasons. I include all game situations (5v5, 4v5, 5v4, etc.) in order to include the maximum amount of shots per player. I only include forwards in the sample, because defensemen take a high volume of shots from the point, which are low-percentage shots that make them difficult to compare in finishing. Additionally, I remove any player with fewer than 10 expected goals in either season in order to remove small denominators that may cause wild swings in the finishing per xG ratios. The seasons are merged on Player ID with 248 players in the dataset, dropping players that don't qualify for all filters in both seasons. In the Robustness section, I apply the same filters to the 2021-22 through 2025-26 seasons. Data courtesy of [MoneyPuck](https://moneypuck.com/data.htm).

## Method

I compared each player's finishing in 2024-25 with their finishing in 2025-26. First, I calculated the correlation between the two seasons for both finishing and finishing per xG. Then I ran a linear regression of 2025-26 finishing on 2024-25 finishing. The slope shows how much of a player's over- or underperformance carries over to the next season: a slope of 1 would mean finishing is pure skill (it fully repeats), and a slope of 0 would mean it is pure luck (none of it repeats).

## Findings

**Finishing is mostly luck, with a real but modest skill component.** About two-thirds of a player's over- or underperformance in one season disappears the next.

- **Regression:** finishing (2025-26) = 0.04 + 0.36 × finishing (2024-25), n = 248.
  - The slope is clearly above 0 (p < 0.001), so some finishing skill carries over from year to year.
  - The slope is clearly below 1 (standard error 0.06, rough 95% range 0.24 to 0.48), so most of it does not.
  - In practice, a player who scores 15 goals above expected one season would be expected to score only about 5 above expected the next.
- **Correlation:** r = 0.37 for finishing (r² ≈ 0.14) and r = 0.30 for finishing per xG (r² ≈ 0.09). One season explains only about 10 to 14% of the variation in the next. The per-xG signal is smaller, partly because raw finishing rewards shot volume, but it does not disappear.

![Finishing in 2024-25 vs 2025-26, with regression line](figures/persistence_scatter.png)

## Caveats

- **Survivorship.** To stay in the sample, a player needs at least 10 xG in *both* seasons. That keeps established, high-volume forwards and drops depth players, so the result may not apply to them. The direction of any bias is unclear. Players with more shots have less noisy finishing, which could raise the slope. But players who lost ice time in 2025-26, possibly because they were finishing poorly, drop out, which could lower it.
- **One era.** The main result uses one season pair. Four pairs from 2021-22 to 2025-26 give the same answer (see Robustness); however, all of these results come from recent seasons. These results may not apply to earlier eras of the NHL, because finishing may not have always worked this way.
- **xG is model-dependent.** Expected goals come from MoneyPuck's model. A different xG model would change every player's finishing numbers, and with them the estimate of how much finishing is skill versus luck.
- **Reading the slope.** One season's finishing is part skill and part luck, and the luck doesn't repeat, so it pulls the slope toward 0. The slope of 0.36 is therefore best read as how much of one season's finishing carries into the next, not as a direct measure of how persistent true finishing skill is. The simulations in the How much is skill section separate luck from skill directly.

## Robustness

I reran the main regression several ways to check that the result doesn't depend on one choice.

| Check | n | Slope | SE |
|---|---|---|---|
| Main result (xG ≥ 10) | 248 | 0.36 | 0.06 |
| xG ≥ 5 | 341 | 0.36 | 0.05 |
| xG ≥ 15 | 168 | 0.38 | 0.07 |
| Drop 2024-25 outliers (2 players) | 246 | 0.35 | 0.06 |
| Drop outliers in either season (7 players) | 241 | 0.28 | 0.06 |
| 2021-22 -> 2022-23 | 237 | 0.36 | 0.07 |
| 2022-23 -> 2023-24 | 238 | 0.42 | 0.06 |
| 2023-24 -> 2024-25 | 242 | 0.36 | 0.06 |
| Pooled 2021-22 to 2025-26 (359 players, SE clustered by player) | 965 | 0.37 | 0.04 |


- **xG cutoff:** the slope barely moves between 5, 10 and 15 xG, so the 10 xG choice isn't driving the result. The 15 xG group is slightly more persistent, which fits the idea that more shots mean less luck, but the difference is within the standard errors.
- **Outliers:** outliers are flagged with Tukey's fences (1.5 × IQR beyond the quartiles). Dropping the two 2024-25 outliers changes almost nothing. Dropping outliers in either season lowers the slope to 0.28. Part of that drop is mechanical: removing extreme values of the outcome (2025-26) flattens the slope by itself.
- **Volume weighting:** for finishing per xG, the slope is 0.30 unweighted and 0.33 when each player is weighted by 2024-25 xG (weighted least squares). High-volume shooters' rates persist slightly more, but again the gap is within noise.
- **More seasons:** the slope is similar in every season pair since 2021-22 (0.36 to 0.42). Pooling all four pairs gives a slope estimate of about 0.37 (95% range 0.30 to 0.44). Many players appear in more than one pair, so I cluster standard errors by player. The 2024-25 -> 2025-26 result is consistent with other recent seasons.

![Slope by season pair, with pooled estimate](figures/slope_by_pair.png)

In every version, the slope stays clearly above 0 and far below 1: finishing is mostly luck, with a real but modest skill component.

## How much is skill?

The regression measures how much finishing carries over from one season to the next. A simulation answers a similar question more directly: how much of the spread in one season's finishing would luck alone produce?

I took the 295 forwards with at least 10 xG in 2025-26 and replayed their season 5,000 times, assuming finishing was pure luck. Each player keeps their real number of unblocked shots and their real xG, but every shot goes in at random. I ran a binomial model, where each player's shots go in with a probability equal to their xG per shot, and a Poisson model where a player's goal total is drawn at random around their xG. Then, I compared the variance of real finishing with the average variance of finishing in the simulated seasons. Assuming that luck is independent of skill, the variances add up, so the skill share is the part of the real variance that luck can't explain.

| | Variance of finishing | Skill share |
|---|---|---|
| Real 2025-26 | 26.4 | - |
| Pure luck: binomial (main) | 18.1 | 0.31 |
| Pure luck: Poisson | 19.9 | 0.25 |

- **About a third of the spread in one season's finishing is skill.** The remaining portion is what luck would produce. This is close to the regression slope of 0.37.
- **The difference is primarily in the tails.** Real and simulated finishing overlap almost everywhere, but a handful of real players score 11 or more above expected, while the simulations rarely put any player that high.
- **Binomial versus Poisson.** The Poisson model needs less data (only xG), but treats every shot as if it could produce more than one goal, so it overstates luck. Each shot's luck variance is p*(1-p) in the binomial model, while Poisson counts it as p. The average shot goes in about 9% of the time, so Poisson gives luck about 9% too much credit, dropping the skill share to about 0.25.
- **0.31 is a floor.** The binomial model gives all of the player's shots the same probability, while in reality, some shots are tap-ins, some are point shots, and many are somewhere in between. This makes the true luck variance smaller than that estimated in the model, so skill share is likely higher. The binomial model's estimate is also below the 0.37 slope estimate in part because the regression only includes players who cleared 10 xG in both seasons.

![Real vs pure-luck finishing, 2025-26](figures/luck_vs_real_binom.png)

Both methods give the same answer: in a single season, roughly a third of finishing is skill, and the remaining two-thirds is luck.