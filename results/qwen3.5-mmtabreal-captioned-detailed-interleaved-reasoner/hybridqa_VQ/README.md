

Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/interleaved_reasoning_output.json
Correct Samples: 340; Total Samples: 700
Accuracy: 48.57


interleaved_reasoner - hybridqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/interleaved_reasoning_output.json
Correct Samples: 375; Total Samples: 700
Accuracy: 53.57%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 376; Total Samples: 700
Accuracy: 53.71
LLM as a judge numbers
Correct Samples: 414; Total Samples: 700
Accuracy: 59.14%


Intermediate Pruning Metrics
rows before: 11369; rows after: 5340
cols before: 3255; cols after: 1967
tokens before: 1338974; tokens after: 461828
% row pruned: 53.03
% col pruned: 39.57
% tokens pruned: 65.51


SQL execution Accuracy
sql_exec_success: 668
sql_exec_failures: 32
sql_exec_total: 700
sql_exec_accuracy: 95.43%
sql_exec_example_accuracy: 95.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 164; Total Samples: 700
Accuracy: 23.43


interleaved_reasoner - hybridqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 190; Total Samples: 700
Accuracy: 27.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 161; Total Samples: 700
Accuracy: 23.00


interleaved_reasoner - hybridqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 190; Total Samples: 700
Accuracy: 27.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 216; Total Samples: 700
Accuracy: 30.86


interleaved_reasoner - hybridqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/hybridqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 240; Total Samples: 700
Accuracy: 34.29%
