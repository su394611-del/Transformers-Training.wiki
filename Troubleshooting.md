# Troubleshooting

**`ModuleNotFoundError: transformers/datasets/...`** — Activate the correct virtual environment and install `requirements_distilbert.txt`.

**`No CUDA GPU found`** — Verify the NVIDIA driver, CUDA-enabled PyTorch wheel and `torch.cuda.is_available()`. CPU still works, but slower.

**A training memory error** — Reduce per-device batch size and sequence length, or use a larger device. The tiny 30-row dataset is not a meaningful throughput benchmark.

**Phi-2 dependencies** — Use the `requirements.txt` environment with CUDA-enabled PyTorch. Run `python DPO_SFT.py --validate-data` for a local data check.

**Wiki clone failed** — Confirm that the Wiki is enabled and has a Home page. Check that your Git credential can access the separate `Transformers-Training.wiki.git` repository.
