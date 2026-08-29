

interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5170322133214903                      ROUGE: {'rouge1': np.float64(0.6216434419633892), 'rouge2': np.float64(0.40391928665945454), 'rougeL': np.float64(0.5170322133214903), 'rougeLsum': np.float64(0.5173422343473713)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Correct Samples: 396; Total Samples: 700
Accuracy: 56.57%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 399; Total Samples: 700
Accuracy: 57.00%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10569; rows after: 7877
cols before: 4354; cols after: 2301
tokens before: 1168124; tokens after: 615676
% row pruned: 25.47
% col pruned: 47.15
% tokens pruned: 47.29


SQL execution Accuracy
sql_exec_success: 1015
sql_exec_failures: 385
sql_exec_total: 1400
sql_exec_accuracy: 72.50%
sql_exec_example_accuracy: 74.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5096431026742765                      ROUGE: {'rouge1': np.float64(0.6132260825632767), 'rouge2': np.float64(0.3973595537871447), 'rougeL': np.float64(0.5096431026742765), 'rougeLsum': np.float64(0.5101079978396027)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 373; Total Samples: 700
Accuracy: 53.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5107995781057404                      ROUGE: {'rouge1': np.float64(0.6113519076099596), 'rouge2': np.float64(0.3976078714910948), 'rougeL': np.float64(0.5107995781057404), 'rougeLsum': np.float64(0.5109322265630495)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 389; Total Samples: 700
Accuracy: 55.57%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.517101042447673                      ROUGE: {'rouge1': np.float64(0.6212160095542824), 'rouge2': np.float64(0.4033502470389274), 'rougeL': np.float64(0.517101042447673), 'rougeLsum': np.float64(0.5172978037482192)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Correct Samples: 395; Total Samples: 700
Accuracy: 56.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5105712549357815                      ROUGE: {'rouge1': np.float64(0.6094952011823003), 'rouge2': np.float64(0.3895709242229092), 'rougeL': np.float64(0.5105712549357815), 'rougeLsum': np.float64(0.5106905986465842)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 310; Total Samples: 700
Accuracy: 44.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5163886822627104                      ROUGE: {'rouge1': np.float64(0.6205390370739048), 'rouge2': np.float64(0.4035072367235688), 'rougeL': np.float64(0.5163886822627104), 'rougeLsum': np.float64(0.5166682727790195)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 393; Total Samples: 700
Accuracy: 56.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5166464395448671                      ROUGE: {'rouge1': np.float64(0.6207020905688672), 'rouge2': np.float64(0.40311813533269125), 'rougeL': np.float64(0.5166464395448671), 'rougeLsum': np.float64(0.5170539264448553)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Correct Samples: 395; Total Samples: 700
Accuracy: 56.43%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5173160294240942                      ROUGE: {'rouge1': np.float64(0.621173719806078), 'rouge2': np.float64(0.4038000622874462), 'rougeL': np.float64(0.5173160294240942), 'rougeLsum': np.float64(0.5175415433925623)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Correct Samples: 402; Total Samples: 700
Accuracy: 57.43%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 406; Total Samples: 700
Accuracy: 58.00%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10569; rows after: 7877
cols before: 4354; cols after: 2301
tokens before: 1168124; tokens after: 615676
% row pruned: 25.47
% col pruned: 47.15
% tokens pruned: 47.29


SQL execution Accuracy
sql_exec_success: 1015
sql_exec_failures: 385
sql_exec_total: 1400
sql_exec_accuracy: 72.50%
sql_exec_example_accuracy: 74.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5096431026742765                      ROUGE: {'rouge1': np.float64(0.6132260825632767), 'rouge2': np.float64(0.3973595537871447), 'rougeL': np.float64(0.5096431026742765), 'rougeLsum': np.float64(0.5101079978396027)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 373; Total Samples: 700
Accuracy: 53.29%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5096018422774384                      ROUGE: {'rouge1': np.float64(0.6128976400801984), 'rouge2': np.float64(0.39732609832872856), 'rougeL': np.float64(0.5096018422774384), 'rougeLsum': np.float64(0.5100185515739789)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 382; Total Samples: 700
Accuracy: 54.57%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5107995781057404                      ROUGE: {'rouge1': np.float64(0.6113519076099596), 'rouge2': np.float64(0.3976078714910948), 'rougeL': np.float64(0.5107995781057404), 'rougeLsum': np.float64(0.5109322265630495)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 389; Total Samples: 700
Accuracy: 55.57%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5110462424181477                      ROUGE: {'rouge1': np.float64(0.6115145419197439), 'rouge2': np.float64(0.39737908860457105), 'rougeL': np.float64(0.5110462424181477), 'rougeLsum': np.float64(0.511183550254946)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 399; Total Samples: 700
Accuracy: 57.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.517101042447673                      ROUGE: {'rouge1': np.float64(0.6212160095542824), 'rouge2': np.float64(0.4033502470389274), 'rougeL': np.float64(0.517101042447673), 'rougeLsum': np.float64(0.5172978037482192)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Correct Samples: 395; Total Samples: 700
Accuracy: 56.43%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5173153041190715                      ROUGE: {'rouge1': np.float64(0.620637705039156), 'rouge2': np.float64(0.40349606627983), 'rougeL': np.float64(0.5173153041190715), 'rougeLsum': np.float64(0.5175248001119206)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Correct Samples: 394; Total Samples: 700
Accuracy: 56.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5105712549357815                      ROUGE: {'rouge1': np.float64(0.6094952011823003), 'rouge2': np.float64(0.3895709242229092), 'rougeL': np.float64(0.5105712549357815), 'rougeLsum': np.float64(0.5106905986465842)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 310; Total Samples: 700
Accuracy: 44.29%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5109520820561615                      ROUGE: {'rouge1': np.float64(0.6094404262483637), 'rouge2': np.float64(0.3895128618194476), 'rougeL': np.float64(0.5109520820561615), 'rougeLsum': np.float64(0.5108027839473521)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 317; Total Samples: 700
Accuracy: 45.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5163886822627104                      ROUGE: {'rouge1': np.float64(0.6205390370739048), 'rouge2': np.float64(0.4035072367235688), 'rougeL': np.float64(0.5163886822627104), 'rougeLsum': np.float64(0.5166682727790195)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 393; Total Samples: 700
Accuracy: 56.14%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5166213931394606                      ROUGE: {'rouge1': np.float64(0.6201462967552918), 'rouge2': np.float64(0.403510601186157), 'rougeL': np.float64(0.5166213931394606), 'rougeLsum': np.float64(0.5168657958583247)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 394; Total Samples: 700
Accuracy: 56.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5166464395448671                      ROUGE: {'rouge1': np.float64(0.6207020905688672), 'rouge2': np.float64(0.40311813533269125), 'rougeL': np.float64(0.5166464395448671), 'rougeLsum': np.float64(0.5170539264448553)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Correct Samples: 395; Total Samples: 700
Accuracy: 56.43%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.5170430375317774                      ROUGE: {'rouge1': np.float64(0.62038381178951), 'rouge2': np.float64(0.4030778725195131), 'rougeL': np.float64(0.5170430375317774), 'rougeLsum': np.float64(0.5173394999111336)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Correct Samples: 401; Total Samples: 700
Accuracy: 57.29%
