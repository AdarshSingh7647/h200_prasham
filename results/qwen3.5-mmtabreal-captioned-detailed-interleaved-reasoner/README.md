# Experiment: qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner

## Configuration
- Source: run_configs/qwen35/detailed_captioned_interleaved_reasoner.json
- Dataset: all_multimodal_datasets
- Engine: vllm

## Steps Executed
  - Step 1: Column Selection (SQL)
  - Step 2: Column Selection (Text)
  - Step 3: Row Selection (SQL)
  - Step 4: Row Selection (Text)
  - Step 6: Reason Generation (Text)
  - Final Evaluation

## Steps Skipped
  - Step 5: Reason Generation (SQL)
