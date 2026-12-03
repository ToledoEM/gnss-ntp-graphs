# Stats

The Stats tab summarises the server's performance over the last 24 hours or 7 days, in the style of NTPsec's `ntpviz`. The collector recomputes it every 15 minutes (`[intervals] stats`).

![Stats tab](../assets/screenshots/page-stats.png)

## Window and source

![Window buttons and source line](../assets/screenshots/stats-head.png)

The `24h` and `7d` buttons pick the window. The range buttons are hidden on this tab.

The line next to them says where the offset figures come from and how far apart the samples are:

| Source shown | Meaning |
|---|---|
| `polled samples` | The collector's own polls, one per `[intervals] ntp` (60 s) |
| `chrony tracking.log` | chrony's statistics log, see [Daemon logs](../configuration/daemon-logs.md) |
| `ntpd loopstats` | ntpd's statistics log |

"Sample spacing" is the median gap between samples. It is the shortest averaging time on the Allan deviation graph. The time at the end says when the collector last computed the page.

## Offset histogram

![Offset histogram](../assets/screenshots/graph-hist.png)

How often each offset value occurred during the window, in 50 bins. The bins span the central 98% of samples, from the 1st to the 99th percentile. Samples outside that span are added to the end bins, so a tall bar at either edge holds the outliers from that side.

A narrow, symmetric peak centred on zero is what you want. A peak away from zero means a constant bias, for example an uncorrected cable or receiver delay. Two peaks usually mean the server switched between references during the window.

## Allan deviation

![Allan deviation graph](../assets/screenshots/graph-adev.png)

The Allan deviation (ADEV) measures frequency stability against averaging time tau. Both axes are logarithmic. Tau is in seconds, and ADEV is a fraction (1e-9 means one part per billion).

The collector computes the overlapping Allan deviation from the offset samples, after placing them on a regular grid at the sample spacing. It picks averaging factors about ten per decade, up to 30 points, and skips any sample triple that crosses a gap.

Read it from left to right. The curve normally falls as tau grows, because averaging cancels short-term noise. Where it flattens or turns upward, a slower effect such as temperature drift takes over. With polled samples the curve starts at 60 s, so a [daemon log](../configuration/daemon-logs.md) with finer spacing shows more of the short-term end.

## Frequency and offset vs CPU temperature

![Frequency vs CPU temperature with outliers included](../assets/screenshots/graph-temp-freq.png)

One point per bucket (5 minutes in the 24h window, 30 minutes in 7d) with the CPU temperature on the x axis and the average frequency correction or offset on the y axis. The dashed line is a straight-line fit. The screenshot includes [outliers](#outliers). The caption gives:

| | |
|---|---|
| slope | Change per °C: ppm/°C for frequency, ms/°C (or µs/°C) for offset |
| r | Pearson correlation, from -1 to 1 |
| n | Number of buckets used in the fit |
| outliers hidden | Number of buckets left out. Not shown when there are none |

For frequency, an r close to 1 or -1 means temperature explains most of the correction, and the slope is the crystal's temperature coefficient at this operating point. Typical crystals sit around 0.1 to 1 ppm/°C. An r near 0 means something else drives the frequency, or the temperature hardly moved in the window. Offset is normally centred on zero whatever the temperature, because the daemon steers it there. A clear slope in the offset plot means the daemon lags behind fast temperature changes; a longer poll interval or a steadier case temperature helps.

Both graphs are hidden on hosts that record no CPU temperature.

### Outliers

A software update or another burst of load can heat the CPU well past its usual range. A few hot points then tilt the least-squares line and squash the rest of the plot into a corner.

![Offset vs CPU temperature with outliers included](../assets/screenshots/graph-temp-offset.png)

Nearly all the points here lie between 49 and 52 °C, with an offset close to zero. The few at up to 59 °C come from a software update. With them in the fit, the slope is 0.0050 ms/°C and r is 0.75.

Use the `outliers` button, next to the window buttons, to switch both graphs:

| Button | Effect |
|---|---|
| `outliers: removed` | Leaves outliers out of the plot and the fit |
| `outliers: included` | Draws every point and uses them all in the fit |

The browser remembers your choice. Until you make one, the page follows [`remove_outliers`](../configuration/web-page.md) in the config, which is `true` by default. The button does not affect the stored data, the tables or the other graphs.

To find outliers, the collector first fits a Theil-Sen line. Its slope is the median of the slopes between all pairs of points, so a few extreme points barely move it. The collector then takes each point's vertical distance from that line and estimates the standard deviation as 1.4826 times the median distance. Points more than 3.5 standard deviations away are outliers, and the line on the graph is the least-squares fit of the rest. A hot point that follows the trend stays in. The collector checks each graph separately, so the two counts can differ.

This works while fewer than about 29% of the points are abnormal, or 7 hours of the 24h window.

## System and GNSS table

![System and GNSS statistics table](../assets/screenshots/table-stats.png)

One row per quantity, with these columns:

| Column | Meaning |
|---|---|
| n | Number of samples in the window |
| mean | Arithmetic mean |
| stddev | Sample standard deviation |
| p1, p5, p50, p95, p99 | Percentiles, with linear interpolation between samples. p50 is the median |
| range90 | p95 minus p5: the span holding the central 90% of samples |
| range98 | p99 minus p1: the span holding the central 98% |

Rows:

| Row | Source |
|---|---|
| offset | System offset (from the daemon log if configured) |
| sys jitter | System jitter |
| frequency ppm | Frequency correction (from the daemon log if configured) |
| root delay, root disp | Root delay and dispersion |
| CPU temp °C | CPU temperature of the collector's host |
| sats used | Satellites in use |
| avg SNR dB-Hz | Average signal of satellites in use |
| TDOP, HDOP | Time and horizontal dilution of precision |

range90 and range98 are the most useful single numbers for comparing periods. Unlike the standard deviation, a handful of outliers barely moves them.

GNSS rows have more samples than system rows because the collector polls GPS every 15 seconds instead of every 60.

## Peers table

![Peer statistics table](../assets/screenshots/table-peer-stats.png)

| Column | Meaning |
|---|---|
| remote | Peer address or name. Peers in `hide_peers` are still listed here |
| n | Number of polls in the window |
| offset p50 | Median offset |
| offset 90% range | p95 minus p5 of the offset |
| delay p50, jitter p50 | Median delay and jitter |
| reach 377 % | Share of polls where all of the last 8 polls had answered (reach 377 octal) |

A reach 377 share below 100% on a network server means lost packets. On a refclock it means the receiver or gpsd dropped out.
