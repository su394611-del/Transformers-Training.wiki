# Artifacts and Checkpoints


```mermaid
flowchart LR
    A[Training run] --> B[support_classifier checkpoints]
    B --> C[support_classifier/best_model]
    C --> D[Model weights + config]
    C --> E[Tokenizer files]
    A --> F[support_classifier_frozen runs]
    G[Proposed Phi-2 SFT] -.-> H[sft_output / sft_model]
    H -.-> I[dpo_output / dpo_model]
    J[.gitignore] -.->|excludes large weights, cache, venv| B
```


## Actual output paths configured in source

| Directory | Meaning |
|---|---|
| `support_classifier/` | Full fine-tuning outputs and checkpoints |
| `support_classifier/best_model/` | Saved best full model and tokenizer |
| `support_classifier_frozen/` | Frozen-backbone experiment output directory (configured with `save_strategy='no'`) |
| `sft_output/`, `sft_model/` | Referenced by unfinished SFT draft, not verified outputs |
| `dpo_output/`, `dpo_model/` | Referenced by unfinished DPO draft, not verified outputs |

Model files can be large; keep them out of Git unless a deliberate release and licensing review has taken place. See [[Security-and-Licensing]].
