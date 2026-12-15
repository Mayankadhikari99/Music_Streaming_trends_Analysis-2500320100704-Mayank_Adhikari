# Insights Summary
## Project 23: Music Streaming Trends Analysis

### 1. Top Artists, Tracks & Streaming Concentration
Across **3,000 deduplicated tracks** totaling **88.852 billion streams** (average popularity **62.41 / 100**), streaming volume is heavily concentrated among Superstar artists:
- **Top 3 Artists:** **Drake** (`10,828.68M` streams), **Bad Bunny** (`9,318.27M`), and **Taylor Swift** (`8,889.72M`).
- **Top 10 Artists** (Drake, Bad Bunny, Taylor Swift, Ed Sheeran, BTS, The Weeknd, Kendrick Lamar, Dua Lipa, Ariana Grande, Coldplay) account for **64.72B streams (~72.8% of total platform streams)**.
- **Top Track:** *Golden Vibe (Pt. 2)* by **Drake** (`810.60M` streams, popularity `99.0`).

### 2. Genre & Regional Dominance
- **Pop** leads all genres with **27,831.79M streams (31.3%)**, followed by **Hip-Hop** (`19,548.63M`, 22.0%) and **Latin** (`11,014.43M`, 12.4%).
- **K-Pop** (`8,651.58M`, 9.7%), **R&B** (`6,961.80M`, 7.8%), and **Rock** (`4,176.95M`, 4.7%) form the secondary tier, while **Electronic/Dance**, **Afrobeats**, **Indie/Alt**, and **Country** represent high-engagement niche segments.
- **Regional Concentration:** **North America** drives `47,473.84M` streams (53.4%), followed by **Europe** (`18,602.89M`, 20.9%), **Latin America** (`11,014.43M`, 12.4%), and **Asia** (`8,651.58M`, 9.7%).

### 3. Duration, Mood & Explicit Track Analysis
- **Short Tracks Outperform:** Tracks under 3.0 minutes (`Short (<3.0m)`, 1,045 tracks) average **32.73M streams** and **64.70 popularity**, compared to **20.73M streams** and **57.60 popularity** for tracks over 3.75 minutes.
- **Mood Quadrant Impact:** **High Energy / Positive** tracks (1,218 tracks) lead both average streams (**32.04M**) and popularity (**64.63**), while **Melancholic / Calm** tracks average **24.72M streams** and **57.75 popularity**.
- **Explicit vs. Non-Explicit:** Explicit tracks (`n = 1,010`, 33.67% share) average **33.60M streams** vs. **27.60M** for non-explicit tracks (`n = 1,990`), a statistically significant difference (Mann-Whitney $U = 1,094,284$, $p = 6.76 \times 10^{-5}$).

### 4. Yearly Audio-Feature Trends (2015–2025)
- **Rising Danceability:** Average danceability steadily increased from 2015 to 2025, reflecting the growth of rhythm-driven Pop, Hip-Hop, Latin, and Afrobeats tracks.
- **Shorter Track Durations:** Average track length declined consistently over the decade, aligning with streaming-era listener retention and short-form social discovery.
- **Lower Acousticness & Higher Loudness:** Mainstream production has shifted toward brighter, louder, electronically produced mixes.

### 5. Drivers of Track Popularity (Pearson & Spearman Correlation)
Correlation analysis against `popularity` confirms consistent linear and monotonic relationships:
- **Loudness (`r = +0.4021`, `rho = +0.3767`)**: Strongest positive driver — louder, professionally mastered tracks achieve higher popularity.
- **Acousticness (`r = -0.3897`, `rho = -0.3518`)**: Strongest negative correlate — acoustic-heavy tracks see lower mass-market chart reach.
- **Danceability (`r = +0.3573`, `rho = +0.3454`)**: Rhythmically engaging tracks perform significantly better in playlists and charts.
- **Energy (`r = +0.2212`, `rho = +0.2109`)**, **Instrumentalness (`r = -0.2151`)**, and **Duration (`r = -0.2032`)**: Upbeat, concise, vocal-forward studio tracks dominate streaming charts.
