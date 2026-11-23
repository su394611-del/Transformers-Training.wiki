# Known Issues and Implementation Gaps

| Severity | Area | Finding / next step |
|---|---|---|
| High | Preference pipeline | No validated Phi-2 training, checkpoint reload, DPO reference-policy test, or preference evaluation. |
| Medium | Dataset | 30 classifier rows with only six validation cases; 6 SFT examples and 5 preference pairs. |
| Medium | Training compatibility | DistilBERT helper uses version-dependent signatures; runtime validation still needed. |
| Medium | Missing continuous integration | There are no bundled end-to-end tests or pinned lockfiles. |
| Info | Model outputs | The repository ships example data and source code. |

The script passes `python DPO_SFT.py --validate-data`. It uses TRL 0.20 and CUDA for training.

See [[Validation-Report]] and [[Roadmap]].
