# Validation Report

This package validation is **static/offline**. It does not claim that all training has been executed.

| Check | Result |
|---|---|
| ZIP extraction / path traversal checks | Passed |
| `DistilBERT_Colab_Fixed_2026.py` Python AST parse | Passed |
| `DistilBERT_Colab_Fixed_2026.ipynb` JSON structure | Passed |
| Notebook Python code cells AST parse | Passed |
| `DPO_SFT.py` Python syntax | **Failed (original source; line 44)** |
| Wiki cross-links, Mermaid block count and ZIP integrity | Checked by package validator |
| Actual DistilBERT model download and training | Not tested |
| Actual Phi-2 SFT / DPO / ORPO execution | Not tested / unfinished |
| CUDA multi-GPU execution | Not tested |

The full file-by-file validation report is in the main repository at `docs/VALIDATION.md`. Run `python scripts/check-package.py` in the extracted repository root for local structural checks.
