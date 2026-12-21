# Local performance observations

Ryzen 7 5700X, RTX 5060 8 GB, 16 GB RAM, Windows 10, Series S profile, 1920×1080 output, DLSS Balanced, frame generation off, 30 FPS cap. Internal resolution differs from output.

| Sample | Mean rendered FPS | Longest frame interval |
|---|---:|---:|
| 306 seconds | 28.51 | 2150.5 ms |
| Later 30.54 seconds | 29.96 | 74.3 ms |

Averages use the sum of rendered frames divided by the sum of reporting intervals. These samples come from the same local session. Route, loading screens and background activity were uncontrolled. The short sample does not represent a full session. No performance advantage over upstream is established.

For a matched retest, log the same route for at least five minutes on each build, record cache state and graphics options, and compare frame times with generation disabled.
