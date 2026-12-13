# Assignment Gamma
- [01 Worked solutions](Class%20Activity/01-worked-solutions.ipynb)
- [02 Activity code](Class%20Activity/02-activity-code.ipynb)
- [03 Market monitor](Class%20Activity/03-market-monitor.ipynb)
## Saved benchmark
Question 3 replays 18 synthetic events across two shops.
| Method | Incident precision | Incident recall | Incident F1 | Forecast MAE | p95 latency |
|---|---:|---:|---:|---:|---:|
| Fixed thresholds and last observation | 1.000 | 0.364 | 0.533 | 2.938 | 0.01 ms |
| LangGraph and local LLM | 0.833 | 0.909 | 0.870 | 3.094 | 272.74 ms |
The hybrid retrieval shortlist contained the expected policy in 10 of 10 labeled cases. The final validated citation matched in 6 of 10. Runtime varies by machine.
