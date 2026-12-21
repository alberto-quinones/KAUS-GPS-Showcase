# Results

Each result says whether it was measured with a real phone or simulated.

## Measured

Test phone: Samsung Galaxy S25 FE.

| Test | Conditions | Result |
| --- | --- | --- |
| Mapping session, v1.3.0 | One indoor session | 151 steps, 344 radio readings |
| App vs. MATLAB, sources with good geometry | Same session, 6 of 19 sources | Differences of 0.4 to 4.2 m, median 1.6 m |
| App vs. MATLAB, sources with few readings | Same session | Differences of 9 to 30 m |

These differences compare two independent calculations. The true position of the routers was not surveyed.

**A failure that led to a fix.** On a walk of about 120 m, version 1.2.1 registered only 22 steps. The cause was the phone's built-in step counter, so version 1.3.0 uses a new one.

## Simulated

Scenario: 4 km route with 4 turns, 4 cell sites with 3 sectors each, realistic signal noise, 20 runs.

| Test | v1.4 | v1.5 |
| --- | :---: | :---: |
| Cell tower error, median | 25 m | 32 m |
| Cell tower error, 90th percentile | 163 m | 54 m |
| Errors above 150 m | 11 % | 2.5 % |

Version 1.5 gives up a little typical accuracy to avoid most large errors. The real tower was inside the app's 95 % error ellipse in 96 % of the cases.

| Phone position without GPS, 3.4 km more | Median error | 90th percentile |
| --- | :---: | :---: |
| Steps only | 42 m | 107 m |
| With mapped cell towers | 30 m | 63 m |

![Simulated cell coverage](img/cell-coverage-simulation.png)

*Simulation, not a field test: 3D cell coverage with four towers.*

## Known limitations

- Radio signal strength is noisy. Accuracy depends on walking with turns around the sources.
- Without GPS, the error grows with the distance walked.
- On a straight path, the app cannot tell which side a source is on.
- Android limits how often an app can scan Wi-Fi.
- Phones and other devices that change their Bluetooth address cannot be mapped.

[Back to the project](README.md)
