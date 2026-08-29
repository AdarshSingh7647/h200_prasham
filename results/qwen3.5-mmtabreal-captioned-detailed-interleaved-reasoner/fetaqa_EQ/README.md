

interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2256666827469846                      ROUGE: {'rouge1': np.float64(0.2530855539105144), 'rouge2': np.float64(0.12646071002763426), 'rougeL': np.float64(0.2256666827469846), 'rougeLsum': np.float64(0.22756152996766976)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Correct Samples: 338; Total Samples: 700
Accuracy: 48.29%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 316; Total Samples: 700
Accuracy: 45.14%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10569; rows after: 4850
cols before: 4354; cols after: 2240
tokens before: 1168124; tokens after: 402812
% row pruned: 54.11
% col pruned: 48.55
% tokens pruned: 65.52


SQL execution Accuracy
sql_exec_success: 666
sql_exec_failures: 34
sql_exec_total: 700
sql_exec_accuracy: 95.14%
sql_exec_example_accuracy: 95.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20564572727548291                      ROUGE: {'rouge1': np.float64(0.23201322528333979), 'rouge2': np.float64(0.11202555161730085), 'rougeL': np.float64(0.20564572727548291), 'rougeLsum': np.float64(0.20842220040578732)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 307; Total Samples: 700
Accuracy: 43.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20638236335704224                      ROUGE: {'rouge1': np.float64(0.23065874298777483), 'rouge2': np.float64(0.11189107655325434), 'rougeL': np.float64(0.20638236335704224), 'rougeLsum': np.float64(0.20824115655491898)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 309; Total Samples: 700
Accuracy: 44.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.21944999541264412                      ROUGE: {'rouge1': np.float64(0.24725779837805711), 'rouge2': np.float64(0.12414716676252106), 'rougeL': np.float64(0.21944999541264412), 'rougeLsum': np.float64(0.22128007532481841)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Correct Samples: 329; Total Samples: 700
Accuracy: 47.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20513518072021464                      ROUGE: {'rouge1': np.float64(0.2315988423787706), 'rouge2': np.float64(0.11317200599866789), 'rougeL': np.float64(0.20513518072021464), 'rougeLsum': np.float64(0.20626697161433633)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 239; Total Samples: 700
Accuracy: 34.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.22019666151368453                      ROUGE: {'rouge1': np.float64(0.24622949614250286), 'rouge2': np.float64(0.12405165922678557), 'rougeL': np.float64(0.22019666151368453), 'rougeLsum': np.float64(0.22216878271361917)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 334; Total Samples: 700
Accuracy: 47.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.21859868385935627                      ROUGE: {'rouge1': np.float64(0.24546588096416377), 'rouge2': np.float64(0.12396569817910696), 'rougeL': np.float64(0.21859868385935627), 'rougeLsum': np.float64(0.2208050704983496)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Correct Samples: 324; Total Samples: 700
Accuracy: 46.29%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2255199195763582                      ROUGE: {'rouge1': np.float64(0.25279410249833195), 'rouge2': np.float64(0.12702962659030165), 'rougeL': np.float64(0.2255199195763582), 'rougeLsum': np.float64(0.22709635155692925)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output.json
Correct Samples: 338; Total Samples: 700
Accuracy: 48.29%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 308; Total Samples: 700
Accuracy: 44.00%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10569; rows after: 4850
cols before: 4354; cols after: 2240
tokens before: 1168124; tokens after: 402812
% row pruned: 54.11
% col pruned: 48.55
% tokens pruned: 65.52


SQL execution Accuracy
sql_exec_success: 666
sql_exec_failures: 34
sql_exec_total: 700
sql_exec_accuracy: 95.14%
sql_exec_example_accuracy: 95.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20564572727548291                      ROUGE: {'rouge1': np.float64(0.23201322528333979), 'rouge2': np.float64(0.11202555161730085), 'rougeL': np.float64(0.20564572727548291), 'rougeLsum': np.float64(0.20842220040578732)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 307; Total Samples: 700
Accuracy: 43.86%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20528472745940982                      ROUGE: {'rouge1': np.float64(0.23230617485959393), 'rouge2': np.float64(0.11198092220425554), 'rougeL': np.float64(0.20528472745940982), 'rougeLsum': np.float64(0.20793143099411487)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 304; Total Samples: 700
Accuracy: 43.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20638236335704224                      ROUGE: {'rouge1': np.float64(0.23065874298777483), 'rouge2': np.float64(0.11189107655325434), 'rougeL': np.float64(0.20638236335704224), 'rougeLsum': np.float64(0.20824115655491898)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 309; Total Samples: 700
Accuracy: 44.14%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2059528631956985                      ROUGE: {'rouge1': np.float64(0.23112005253637719), 'rouge2': np.float64(0.11230450732658115), 'rougeL': np.float64(0.2059528631956985), 'rougeLsum': np.float64(0.20752333848858978)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 306; Total Samples: 700
Accuracy: 43.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.21944999541264412                      ROUGE: {'rouge1': np.float64(0.24725779837805711), 'rouge2': np.float64(0.12414716676252106), 'rougeL': np.float64(0.21944999541264412), 'rougeLsum': np.float64(0.22128007532481841)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Correct Samples: 329; Total Samples: 700
Accuracy: 47.00%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2194138052829434                      ROUGE: {'rouge1': np.float64(0.24708305043145382), 'rouge2': np.float64(0.12429835422595187), 'rougeL': np.float64(0.2194138052829434), 'rougeLsum': np.float64(0.22108821518766458)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/column_union/interleaved_reasoning_output.json
Correct Samples: 334; Total Samples: 700
Accuracy: 47.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20513518072021464                      ROUGE: {'rouge1': np.float64(0.2315988423787706), 'rouge2': np.float64(0.11317200599866789), 'rougeL': np.float64(0.20513518072021464), 'rougeLsum': np.float64(0.20626697161433633)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 239; Total Samples: 700
Accuracy: 34.14%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.20444091599203296                      ROUGE: {'rouge1': np.float64(0.23087436139513762), 'rouge2': np.float64(0.11332951387169433), 'rougeL': np.float64(0.20444091599203296), 'rougeLsum': np.float64(0.20583727673861912)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 239; Total Samples: 700
Accuracy: 34.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.22019666151368453                      ROUGE: {'rouge1': np.float64(0.24622949614250286), 'rouge2': np.float64(0.12405165922678557), 'rougeL': np.float64(0.22019666151368453), 'rougeLsum': np.float64(0.22216878271361917)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 334; Total Samples: 700
Accuracy: 47.71%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2198840383098592                      ROUGE: {'rouge1': np.float64(0.24627925888812716), 'rouge2': np.float64(0.12424534136987825), 'rougeL': np.float64(0.2198840383098592), 'rougeLsum': np.float64(0.22178039955460943)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 338; Total Samples: 700
Accuracy: 48.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.21859868385935627                      ROUGE: {'rouge1': np.float64(0.24546588096416377), 'rouge2': np.float64(0.12396569817910696), 'rougeL': np.float64(0.21859868385935627), 'rougeLsum': np.float64(0.2208050704983496)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Correct Samples: 324; Total Samples: 700
Accuracy: 46.29%


interleaved_reasoner - fetaqa - EQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2182484802836457                      ROUGE: {'rouge1': np.float64(0.24519919979181154), 'rouge2': np.float64(0.12439744493135652), 'rougeL': np.float64(0.2182484802836457), 'rougeLsum': np.float64(0.2202031133942952)}


interleaved_reasoner - fetaqa - EQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_EQ/row_union/interleaved_reasoning_output.json
Correct Samples: 337; Total Samples: 700
Accuracy: 48.14%
