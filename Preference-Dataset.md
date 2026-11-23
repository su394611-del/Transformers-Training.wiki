# Preference Dataset Design

`DPO_SFT.py` defines five preference pairs. Each pair has `prompt`, `chosen`, and `rejected` fields. `python DPO_SFT.py --validate-data` checks the records without loading a model.


```mermaid
flowchart LR
    A[Prompt] --> D[Preference record]
    B[Chosen preferred response] --> D
    C[Rejected less-preferred response] --> D
    D --> E{Data validation: future work}
    E -->|valid| F[DPO trainer: proposed]
    E -->|invalid| G[Reject / repair record]
```


## Quality checks before a real DPO experiment

- Validate every record has all three nonempty string values.
- Normalize prompt formatting to the selected model's tokenizer/template.
- Confirm chosen responses are consistently preferable, avoid label leakage, and maintain a separate held-out preference evaluation set.
- Revisit whether length, formatting, or canned answers are spurious preference signals.
- Protect private or proprietary prompts from publishing.

The ORPO block is a triple-quoted string and is not executed.
