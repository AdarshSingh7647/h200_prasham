

interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4167804530046414                      ROUGE: {'rouge1': np.float64(0.5008902709322176), 'rouge2': np.float64(0.272447390689132), 'rougeL': np.float64(0.4167804530046414), 'rougeLsum': np.float64(0.41707019564218606)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output.json
Correct Samples: 305; Total Samples: 612
Accuracy: 49.84%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 305; Total Samples: 612
Accuracy: 49.84%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 8284; rows after: 4317
cols before: 3840; cols after: 1975
tokens before: 855244; tokens after: 277623
% row pruned: 47.89
% col pruned: 48.57
% tokens pruned: 67.54


SQL execution Accuracy
sql_exec_success: 957
sql_exec_failures: 267
sql_exec_total: 1224
sql_exec_accuracy: 78.19%
sql_exec_example_accuracy: 79.74%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4110300749748026                      ROUGE: {'rouge1': np.float64(0.49476022085385174), 'rouge2': np.float64(0.2692744781297802), 'rougeL': np.float64(0.4110300749748026), 'rougeLsum': np.float64(0.4112988744704884)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 275; Total Samples: 612
Accuracy: 44.93%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4127504052629203                      ROUGE: {'rouge1': np.float64(0.49755488077562693), 'rouge2': np.float64(0.2697353320120892), 'rougeL': np.float64(0.4127504052629203), 'rougeLsum': np.float64(0.4133058990300963)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 299; Total Samples: 612
Accuracy: 48.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.416550657407955                      ROUGE: {'rouge1': np.float64(0.5007940214139324), 'rouge2': np.float64(0.2721286198407734), 'rougeL': np.float64(0.416550657407955), 'rougeLsum': np.float64(0.4167490014751122)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Correct Samples: 298; Total Samples: 612
Accuracy: 48.69%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41298680407655614                      ROUGE: {'rouge1': np.float64(0.4942927616279104), 'rouge2': np.float64(0.2682536423709796), 'rougeL': np.float64(0.41298680407655614), 'rougeLsum': np.float64(0.41355969173999163)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 269; Total Samples: 612
Accuracy: 43.95%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41567205765222937                      ROUGE: {'rouge1': np.float64(0.5000827358133615), 'rouge2': np.float64(0.27248260765939325), 'rougeL': np.float64(0.41567205765222937), 'rougeLsum': np.float64(0.4159400937357056)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 302; Total Samples: 612
Accuracy: 49.35%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4154901795773768                      ROUGE: {'rouge1': np.float64(0.5000120309260867), 'rouge2': np.float64(0.2719136097966644), 'rougeL': np.float64(0.4154901795773768), 'rougeLsum': np.float64(0.415733846073493)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Correct Samples: 303; Total Samples: 612
Accuracy: 49.51%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4158112808373046                      ROUGE: {'rouge1': np.float64(0.5011609662362939), 'rouge2': np.float64(0.2724073057033525), 'rougeL': np.float64(0.4158112808373046), 'rougeLsum': np.float64(0.41720556828465855)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output.json
Correct Samples: 302; Total Samples: 612
Accuracy: 49.35%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 303; Total Samples: 612
Accuracy: 49.51%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 8284; rows after: 4317
cols before: 3840; cols after: 1975
tokens before: 855244; tokens after: 277623
% row pruned: 47.89
% col pruned: 48.57
% tokens pruned: 67.54


SQL execution Accuracy
sql_exec_success: 957
sql_exec_failures: 267
sql_exec_total: 1224
sql_exec_accuracy: 78.19%
sql_exec_example_accuracy: 79.74%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4110300749748026                      ROUGE: {'rouge1': np.float64(0.49476022085385174), 'rouge2': np.float64(0.2692744781297802), 'rougeL': np.float64(0.4110300749748026), 'rougeLsum': np.float64(0.4112988744704884)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 275; Total Samples: 612
Accuracy: 44.93%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4104930849057892                      ROUGE: {'rouge1': np.float64(0.4950171172517094), 'rouge2': np.float64(0.2691367107814363), 'rougeL': np.float64(0.4104930849057892), 'rougeLsum': np.float64(0.41174094304674763)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 282; Total Samples: 612
Accuracy: 46.08%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4127504052629203                      ROUGE: {'rouge1': np.float64(0.49755488077562693), 'rouge2': np.float64(0.2697353320120892), 'rougeL': np.float64(0.4127504052629203), 'rougeLsum': np.float64(0.4133058990300963)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 299; Total Samples: 612
Accuracy: 48.86%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41197712299064626                      ROUGE: {'rouge1': np.float64(0.498368588759152), 'rouge2': np.float64(0.26929521399941514), 'rougeL': np.float64(0.41197712299064626), 'rougeLsum': np.float64(0.4131947696953997)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 302; Total Samples: 612
Accuracy: 49.35%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.416550657407955                      ROUGE: {'rouge1': np.float64(0.5007940214139324), 'rouge2': np.float64(0.2721286198407734), 'rougeL': np.float64(0.416550657407955), 'rougeLsum': np.float64(0.4167490014751122)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Correct Samples: 298; Total Samples: 612
Accuracy: 48.69%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.415623275400584                      ROUGE: {'rouge1': np.float64(0.5009062737452668), 'rouge2': np.float64(0.2723232560331126), 'rougeL': np.float64(0.415623275400584), 'rougeLsum': np.float64(0.41692507712217974)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/column_union/interleaved_reasoning_output.json
Correct Samples: 305; Total Samples: 612
Accuracy: 49.84%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41298680407655614                      ROUGE: {'rouge1': np.float64(0.4942927616279104), 'rouge2': np.float64(0.2682536423709796), 'rougeL': np.float64(0.41298680407655614), 'rougeLsum': np.float64(0.41355969173999163)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 269; Total Samples: 612
Accuracy: 43.95%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4120688724365929                      ROUGE: {'rouge1': np.float64(0.49404500538738944), 'rouge2': np.float64(0.2683166342646235), 'rougeL': np.float64(0.4120688724365929), 'rougeLsum': np.float64(0.41359128409724333)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 273; Total Samples: 612
Accuracy: 44.61%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41567205765222937                      ROUGE: {'rouge1': np.float64(0.5000827358133615), 'rouge2': np.float64(0.27248260765939325), 'rougeL': np.float64(0.41567205765222937), 'rougeLsum': np.float64(0.4159400937357056)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 302; Total Samples: 612
Accuracy: 49.35%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41493751008875673                      ROUGE: {'rouge1': np.float64(0.500318809936541), 'rouge2': np.float64(0.2724085536953239), 'rougeL': np.float64(0.41493751008875673), 'rougeLsum': np.float64(0.4160826286304399)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 298; Total Samples: 612
Accuracy: 48.69%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.4154901795773768                      ROUGE: {'rouge1': np.float64(0.5000120309260867), 'rouge2': np.float64(0.2719136097966644), 'rougeL': np.float64(0.4154901795773768), 'rougeLsum': np.float64(0.415733846073493)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Correct Samples: 303; Total Samples: 612
Accuracy: 49.51%


interleaved_reasoner - fetaqa - IQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Total Samples: 612
ROUGE-L: 0.41472716349630445                      ROUGE: {'rouge1': np.float64(0.5001720247732319), 'rouge2': np.float64(0.27200357542464404), 'rougeL': np.float64(0.41472716349630445), 'rougeLsum': np.float64(0.4158795150432707)}


interleaved_reasoner - fetaqa - IQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_IQ/row_union/interleaved_reasoning_output.json
Correct Samples: 302; Total Samples: 612
Accuracy: 49.35%
