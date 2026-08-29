

interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47703560526583144                      ROUGE: {'rouge1': np.float64(0.5782475283981741), 'rouge2': np.float64(0.3520227526678605), 'rougeL': np.float64(0.47703560526583144), 'rougeLsum': np.float64(0.47854770186108003)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Correct Samples: 423; Total Samples: 700
Accuracy: 60.43%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 418; Total Samples: 700
Accuracy: 59.71%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10340; rows after: 4587
cols before: 4006; cols after: 2101
tokens before: 1104338; tokens after: 328535
% row pruned: 55.64
% col pruned: 47.55
% tokens pruned: 70.25


SQL execution Accuracy
sql_exec_success: 1106
sql_exec_failures: 294
sql_exec_total: 1400
sql_exec_accuracy: 79.00%
sql_exec_example_accuracy: 79.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47392073883603586                      ROUGE: {'rouge1': np.float64(0.5723479392585051), 'rouge2': np.float64(0.3472767526157837), 'rougeL': np.float64(0.47392073883603586), 'rougeLsum': np.float64(0.475996768341185)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 405; Total Samples: 700
Accuracy: 57.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4705714154945754                      ROUGE: {'rouge1': np.float64(0.5704063046638498), 'rouge2': np.float64(0.34493076225669167), 'rougeL': np.float64(0.4705714154945754), 'rougeLsum': np.float64(0.47243937052937846)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 411; Total Samples: 700
Accuracy: 58.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47686136358647135                      ROUGE: {'rouge1': np.float64(0.5786450321715436), 'rouge2': np.float64(0.3528941734096678), 'rougeL': np.float64(0.47686136358647135), 'rougeLsum': np.float64(0.4786433410592774)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Correct Samples: 422; Total Samples: 700
Accuracy: 60.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4662748013222071                      ROUGE: {'rouge1': np.float64(0.5659423094363013), 'rouge2': np.float64(0.3397660890087606), 'rougeL': np.float64(0.4662748013222071), 'rougeLsum': np.float64(0.4675832114327255)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 392; Total Samples: 700
Accuracy: 56.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4791820719489733                      ROUGE: {'rouge1': np.float64(0.5803250309421022), 'rouge2': np.float64(0.3540520338334142), 'rougeL': np.float64(0.4791820719489733), 'rougeLsum': np.float64(0.4808418657468998)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 422; Total Samples: 700
Accuracy: 60.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4781072390670209                      ROUGE: {'rouge1': np.float64(0.5798320804974175), 'rouge2': np.float64(0.3530123115107957), 'rougeL': np.float64(0.4781072390670209), 'rougeLsum': np.float64(0.4798719276470245)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Correct Samples: 414; Total Samples: 700
Accuracy: 59.14%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4763832915534453                      ROUGE: {'rouge1': np.float64(0.5785271312644967), 'rouge2': np.float64(0.3520628519218606), 'rougeL': np.float64(0.4763832915534453), 'rougeLsum': np.float64(0.47920201746799784)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Correct Samples: 422; Total Samples: 700
Accuracy: 60.29%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 416; Total Samples: 700
Accuracy: 59.43%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10340; rows after: 4587
cols before: 4006; cols after: 2101
tokens before: 1104338; tokens after: 328535
% row pruned: 55.64
% col pruned: 47.55
% tokens pruned: 70.25


SQL execution Accuracy
sql_exec_success: 1106
sql_exec_failures: 294
sql_exec_total: 1400
sql_exec_accuracy: 79.00%
sql_exec_example_accuracy: 79.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47392073883603586                      ROUGE: {'rouge1': np.float64(0.5723479392585051), 'rouge2': np.float64(0.3472767526157837), 'rougeL': np.float64(0.47392073883603586), 'rougeLsum': np.float64(0.475996768341185)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 405; Total Samples: 700
Accuracy: 57.86%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4735489706069339                      ROUGE: {'rouge1': np.float64(0.5727249940258591), 'rouge2': np.float64(0.34701999383264603), 'rougeL': np.float64(0.4735489706069339), 'rougeLsum': np.float64(0.4763339094882283)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 407; Total Samples: 700
Accuracy: 58.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4705714154945754                      ROUGE: {'rouge1': np.float64(0.5704063046638498), 'rouge2': np.float64(0.34493076225669167), 'rougeL': np.float64(0.4705714154945754), 'rougeLsum': np.float64(0.47243937052937846)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 411; Total Samples: 700
Accuracy: 58.71%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47014535841559                      ROUGE: {'rouge1': np.float64(0.5709097586860734), 'rouge2': np.float64(0.3447703378286566), 'rougeL': np.float64(0.47014535841559), 'rougeLsum': np.float64(0.4727640427743529)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 413; Total Samples: 700
Accuracy: 59.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47686136358647135                      ROUGE: {'rouge1': np.float64(0.5786450321715436), 'rouge2': np.float64(0.3528941734096678), 'rougeL': np.float64(0.47686136358647135), 'rougeLsum': np.float64(0.4786433410592774)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Correct Samples: 422; Total Samples: 700
Accuracy: 60.29%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4765768913661009                      ROUGE: {'rouge1': np.float64(0.5788214547022343), 'rouge2': np.float64(0.3526987184448985), 'rougeL': np.float64(0.4765768913661009), 'rougeLsum': np.float64(0.47916789292841855)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Correct Samples: 419; Total Samples: 700
Accuracy: 59.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4662748013222071                      ROUGE: {'rouge1': np.float64(0.5659423094363013), 'rouge2': np.float64(0.3397660890087606), 'rougeL': np.float64(0.4662748013222071), 'rougeLsum': np.float64(0.4675832114327255)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 392; Total Samples: 700
Accuracy: 56.00%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46597809663988565                      ROUGE: {'rouge1': np.float64(0.5659063020010995), 'rouge2': np.float64(0.33954013540686734), 'rougeL': np.float64(0.46597809663988565), 'rougeLsum': np.float64(0.4681626360758227)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 395; Total Samples: 700
Accuracy: 56.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4791820719489733                      ROUGE: {'rouge1': np.float64(0.5803250309421022), 'rouge2': np.float64(0.3540520338334142), 'rougeL': np.float64(0.4791820719489733), 'rougeLsum': np.float64(0.4808418657468998)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 422; Total Samples: 700
Accuracy: 60.29%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47838852006123755                      ROUGE: {'rouge1': np.float64(0.5807130604774964), 'rouge2': np.float64(0.354147804614789), 'rougeL': np.float64(0.47838852006123755), 'rougeLsum': np.float64(0.4812312818167366)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 427; Total Samples: 700
Accuracy: 61.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4781072390670209                      ROUGE: {'rouge1': np.float64(0.5798320804974175), 'rouge2': np.float64(0.3530123115107957), 'rougeL': np.float64(0.4781072390670209), 'rougeLsum': np.float64(0.4798719276470245)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Correct Samples: 414; Total Samples: 700
Accuracy: 59.14%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.47768282149636015                      ROUGE: {'rouge1': np.float64(0.5799646245450821), 'rouge2': np.float64(0.35303762717559195), 'rougeL': np.float64(0.47768282149636015), 'rougeLsum': np.float64(0.4805610624089318)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Correct Samples: 423; Total Samples: 700
Accuracy: 60.43%
