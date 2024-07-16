# Transition type

The transition type is visible in the results from both the `importAndConsense` function (as column `trans_type`), and from the `loadResultsSummary` function (as column `rate_type`).
Transition types follow the order of parameters, so they run from 0 - 14.
Note however, there is no 13 as this is the parameter representing maximum distance, and thus not a transition rate.

| Number | Transition type |
| ------ | --------------- |
| 0 | Disease transmission via live fish movement |
| 1 | Reinfection after restocking |
| 2 | Infection becomes subclinical |
| 3 | Site recovers |
| 4 | Second outbreak due to subclinical infection |
| 5 | Clearing of latency from infected sites |
| 6 | Detection and reporting of disease |
| 7 | Early surveillance |
| 8 | Late surveillance |
| 9 | Site culling |
| 10 | River-based disease transmission |
| 11 | Fomite-based disease transmission |
| 12 | Contact tracing and detection |
| 13 | **Does not appear** |
| 14 | Fallowing |

# State

The state a site is in is visible in the results from the `importAndCondense` function, under the column `state`.
The first digit indicates the site's infection status and whether it is under secondary controls (i.e. catchment-level controls):

| Number | Status |
|--------|--------|
| 0 | Uninfected |
| 1 | Infected |
| 2 | Uninfected with secondary controls |
| 3 | Infected with secondary controls |

The second digit indicates the primary control the site is under, and whether or not an infection is latent (aka. sub-clinical).

| Number | Status |
|--------|--------|
| 1 | Contact tracing |
| 2 | Early movement controls |
| 3 | Late movement controls |
| 4 | Fallow |
| 5 | Ready to be restocked |
| 6 | Latent |
| 7 | Contact tracing + Latent |
| 8 | Early movement controls + Latent |
| 9 | Late movement controls + Latent |

For example 12 would indicate an infected site under early movement controls.

Maximum number = 39