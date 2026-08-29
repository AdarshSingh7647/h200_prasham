

interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.19392746511488465                      ROUGE: {'rouge1': np.float64(0.22267664863545084), 'rouge2': np.float64(0.09263302750904447), 'rougeL': np.float64(0.19392746511488465), 'rougeLsum': np.float64(0.19559526897611706)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output.json
Correct Samples: 199; Total Samples: 612
Accuracy: 32.52%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 198; Total Samples: 612
Accuracy: 32.35%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 8284; rows after: 2748
cols before: 3840; cols after: 1869
tokens before: 855244; tokens after: 170218
% row pruned: 66.83
% col pruned: 51.33
% tokens pruned: 80.10


SQL execution Accuracy
sql_exec_success: 588
sql_exec_failures: 24
sql_exec_total: 612
sql_exec_accuracy: 96.08%
sql_exec_example_accuracy: 96.08%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.18241583130138653                      ROUGE: {'rouge1': np.float64(0.20790054215825632), 'rouge2': np.float64(0.08183857490059226), 'rougeL': np.float64(0.18241583130138653), 'rougeLsum': np.float64(0.18398250042424896)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 182; Total Samples: 612
Accuracy: 29.74%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.17824238839734147                      ROUGE: {'rouge1': np.float64(0.2024076792027441), 'rouge2': np.float64(0.08290980629194197), 'rougeL': np.float64(0.17824238839734147), 'rougeLsum': np.float64(0.180065874033279)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 190; Total Samples: 612
Accuracy: 31.05%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.19651954468055255                      ROUGE: {'rouge1': np.float64(0.22519648545098925), 'rouge2': np.float64(0.09756796078766403), 'rougeL': np.float64(0.19651954468055255), 'rougeLsum': np.float64(0.19832834172442387)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Correct Samples: 192; Total Samples: 612
Accuracy: 31.37%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.18307943073358413                      ROUGE: {'rouge1': np.float64(0.20827096325814295), 'rouge2': np.float64(0.08605449574139135), 'rougeL': np.float64(0.18307943073358413), 'rougeLsum': np.float64(0.18528247648185353)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 172; Total Samples: 612
Accuracy: 28.10%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.18789872971085833                      ROUGE: {'rouge1': np.float64(0.213109161701851), 'rouge2': np.float64(0.08722198027682718), 'rougeL': np.float64(0.18789872971085833), 'rougeLsum': np.float64(0.18880780487855026)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 188; Total Samples: 612
Accuracy: 30.72%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.18982262876236833                      ROUGE: {'rouge1': np.float64(0.21609217356176982), 'rouge2': np.float64(0.08757187074989037), 'rougeL': np.float64(0.18982262876236833), 'rougeLsum': np.float64(0.19162811168313998)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Correct Samples: 196; Total Samples: 612
Accuracy: 32.03%
