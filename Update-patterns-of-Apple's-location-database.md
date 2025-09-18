
Over the course of a week, I recorded **436,771 location changes** and **10,301 unique BSSIDs** across 10 evenly distributed groups of 5 tile keys.

- **Average distance change:** 0.69 m
- **Minimum distance:** 0.01 m
- **Maximum distance:** 24.87 m
- **Standard deviation:** 1.01 m

<img alt="Average distance moved over time" src="https://r2.duti.dev/blog/images/distance_changes_plot.png" style="max-height:30rem;" />

At first glance, the average distance and tight standard deviation seem artificial. Digging deeper, the update behavior looks even stranger:

<img alt="Distribution of time between updates" src="https://r2.duti.dev/blog/images/unique_locations_analysis.png" style="max-height:20rem;"/>

Most changes involved oscillating between just a handful of unique coordinates (typically 1–6 based on the number of days of recorded data), even though some access points showed up to 93 separate “update” events. This strongly suggests that only **one genuine update occurs per day**, with locations oscillating during the update window rather than reflecting real movement.

<img alt="Distribution of time between updates" src="https://r2.duti.dev/blog/images/update_intervals_analysis.png" style="max-height:20rem;"/>

Every day, there is a consistent **5-hour update window** - from **05:00 to 09:00 UTC** - during which database entries are refreshed. Each access point is guaranteed at least one update every 24 hours, though many are updated multiple times within the window. This clustering explains the bursts of short intervals seen in the update graphs.

Importantly, the update windows are not isolated to specific tiles. Instead, updates occur across large numbers of tiles simultaneously, implying that Apple maintains a **centralized database** rather than distributed, region-specific updates.

**Open questions:**

- The oscillation pattern produces a distinctive distribution shape in the data. This could be intentional, perhaps as a **privacy mechanism** to obscure whether updates are tied to human presence.
- The artificial feel of the distances suggests further smoothing or obfuscation may be applied server-side.
