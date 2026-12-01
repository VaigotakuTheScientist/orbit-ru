# Orbit / RU

A standalone, dark-mode network explorer for Russian-speaking Twitch communities.

## Run
Open `index.html` in a modern browser. No installation or internet connection is required to explore the demo or import a dataset. To host on GitHub Pages, place index.html at the root of a repository and enable Pages for the branch.

## Data modes
- Demo: wholly fictional names and aggregate statistics, not evidence about real people.
- Creator watchlist: candidate Twitch handles; not individually verified and not necessarily currently active. No fabricated overlap or audience counts.
- Import: supply authorized aggregate counts in JSON. Use a single observation window, consistent participation thresholds, and stable channel IDs. Missing edges are unknown, not zero. When no group labels are supplied, weighted modularity local optimization estimates communities; labels are exploratory, not ground truth.

Format: see sample.json (fictional). `size` = unique observed chat participants. `shared` = number observed in both channels. A node may have `size: null` if unknown. Group is optional. No individual identifiers are required. The website does not make Twitch API requests or transmit imported data. Export saves the current aggregate dataset.

## Real-data path
1. Discover Russian-language channels via Twitch Helix Get Streams (`language=ru`), polling across different hours and maintaining an explicit watchlist of smaller creators. The current live roster is not the complete Russian-speaking ecosystem.
2. With appropriate authorization and platform compliance, collect eligible chat participation from Twitch EventSub or obtain licensed aggregate data. The official Get Chatters API requires broadcaster or moderator authorization; it is not an unrestricted list of all viewers. Do not retain or publish individual profiles. Respect deletion/opt-out requests, GDPR and the Twitch developer agreement; verify permitted collection and redistribution before deployment.
3. For each fixed window, compute per-channel distinct eligible chatters and pairwise intersections, discard or suppress small counts where appropriate, and publish aggregate JSON only. Label coverage and timestamps. Import into the site. Production deployment needs a persistent scheduled data source; this project does not include one.

References:
- https://dev.twitch.tv/docs/api/reference/streams
- https://dev.twitch.tv/docs/chat/
- https://dev.twitch.tv/docs/api/reference/chat
- https://legal.twitch.com/en/legal/developer-agreement/
- https://chatmeter.ezzha.ru/map (existing Russian-speaking chat network)

## Metrics
Jaccard = shared / (A+B-shared); containment = shared / min(A,B). Directional overlap = shared / A or shared / B. All are chat participation proxies, not total viewership or personal relationships.