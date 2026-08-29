

interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.17545936723899114                      ROUGE: {'rouge1': np.float64(0.19065141689846501), 'rouge2': np.float64(0.08503787756657108), 'rougeL': np.float64(0.17545936723899114), 'rougeLsum': np.float64(0.17647613345876)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Correct Samples: 262; Total Samples: 700
Accuracy: 37.43%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 246; Total Samples: 700
Accuracy: 35.14%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 11151; rows after: 4933
cols before: 4466; cols after: 2445
tokens before: 1342093; tokens after: 439344
% row pruned: 55.76
% col pruned: 45.25
% tokens pruned: 67.26


SQL execution Accuracy
sql_exec_success: 663
sql_exec_failures: 37
sql_exec_total: 700
sql_exec_accuracy: 94.71%
sql_exec_example_accuracy: 94.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.15257485950589877                      ROUGE: {'rouge1': np.float64(0.16480078899577752), 'rouge2': np.float64(0.06708879686381952), 'rougeL': np.float64(0.15257485950589877), 'rougeLsum': np.float64(0.15310136858789097)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 212; Total Samples: 700
Accuracy: 30.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.15033460636213752                      ROUGE: {'rouge1': np.float64(0.16224485011798556), 'rouge2': np.float64(0.0679416735625331), 'rougeL': np.float64(0.15033460636213752), 'rougeLsum': np.float64(0.15097536693919084)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 210; Total Samples: 700
Accuracy: 30.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.16522196600589642                      ROUGE: {'rouge1': np.float64(0.17801905133751295), 'rouge2': np.float64(0.07577071104119124), 'rougeL': np.float64(0.16522196600589642), 'rougeLsum': np.float64(0.16589496349481736)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 242; Total Samples: 700
Accuracy: 34.57%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.14114095455724165                      ROUGE: {'rouge1': np.float64(0.1557250158707964), 'rouge2': np.float64(0.06074490381336341), 'rougeL': np.float64(0.14114095455724165), 'rougeLsum': np.float64(0.14206773356008784)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 191; Total Samples: 700
Accuracy: 27.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.16460963658428834                      ROUGE: {'rouge1': np.float64(0.17747621284798284), 'rouge2': np.float64(0.07599948384541988), 'rougeL': np.float64(0.16460963658428834), 'rougeLsum': np.float64(0.16486588161111904)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 238; Total Samples: 700
Accuracy: 34.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.16566045699758014                      ROUGE: {'rouge1': np.float64(0.17869729642631965), 'rouge2': np.float64(0.07668144370620782), 'rougeL': np.float64(0.16566045699758014), 'rougeLsum': np.float64(0.16600362241654415)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Correct Samples: 231; Total Samples: 700
Accuracy: 33.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.17559190104109526                      ROUGE: {'rouge1': np.float64(0.19087145953507184), 'rouge2': np.float64(0.08498831999739012), 'rougeL': np.float64(0.17559190104109526), 'rougeLsum': np.float64(0.17590633632395175)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Correct Samples: 262; Total Samples: 700
Accuracy: 37.43%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 239; Total Samples: 700
Accuracy: 34.14%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 11151; rows after: 4933
cols before: 4466; cols after: 2445
tokens before: 1342093; tokens after: 439344
% row pruned: 55.76
% col pruned: 45.25
% tokens pruned: 67.26


SQL execution Accuracy
sql_exec_success: 663
sql_exec_failures: 37
sql_exec_total: 700
sql_exec_accuracy: 94.71%
sql_exec_example_accuracy: 94.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.15257485950589877                      ROUGE: {'rouge1': np.float64(0.16480078899577752), 'rouge2': np.float64(0.06708879686381952), 'rougeL': np.float64(0.15257485950589877), 'rougeLsum': np.float64(0.15310136858789097)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 212; Total Samples: 700
Accuracy: 30.29%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.15232131252875308                      ROUGE: {'rouge1': np.float64(0.16482307542749305), 'rouge2': np.float64(0.06705838315593744), 'rougeL': np.float64(0.15232131252875308), 'rougeLsum': np.float64(0.15309481777580153)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 204; Total Samples: 700
Accuracy: 29.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.15033460636213752                      ROUGE: {'rouge1': np.float64(0.16224485011798556), 'rouge2': np.float64(0.0679416735625331), 'rougeL': np.float64(0.15033460636213752), 'rougeLsum': np.float64(0.15097536693919084)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 210; Total Samples: 700
Accuracy: 30.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.15044695207830966                      ROUGE: {'rouge1': np.float64(0.16271623512311825), 'rouge2': np.float64(0.0680983816859988), 'rougeL': np.float64(0.15044695207830966), 'rougeLsum': np.float64(0.15078541642343463)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 208; Total Samples: 700
Accuracy: 29.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.16522196600589642                      ROUGE: {'rouge1': np.float64(0.17801905133751295), 'rouge2': np.float64(0.07577071104119124), 'rougeL': np.float64(0.16522196600589642), 'rougeLsum': np.float64(0.16589496349481736)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 242; Total Samples: 700
Accuracy: 34.57%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.1648516913297787                      ROUGE: {'rouge1': np.float64(0.177955189886759), 'rouge2': np.float64(0.07579535369783409), 'rougeL': np.float64(0.1648516913297787), 'rougeLsum': np.float64(0.16582405508455492)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 234; Total Samples: 700
Accuracy: 33.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.14114095455724165                      ROUGE: {'rouge1': np.float64(0.1557250158707964), 'rouge2': np.float64(0.06074490381336341), 'rougeL': np.float64(0.14114095455724165), 'rougeLsum': np.float64(0.14206773356008784)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 191; Total Samples: 700
Accuracy: 27.29%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.14122832643613842                      ROUGE: {'rouge1': np.float64(0.15569852578133908), 'rouge2': np.float64(0.06100871320042091), 'rougeL': np.float64(0.14122832643613842), 'rougeLsum': np.float64(0.14179140490680753)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 194; Total Samples: 700
Accuracy: 27.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.16460963658428834                      ROUGE: {'rouge1': np.float64(0.17747621284798284), 'rouge2': np.float64(0.07599948384541988), 'rougeL': np.float64(0.16460963658428834), 'rougeLsum': np.float64(0.16486588161111904)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 238; Total Samples: 700
Accuracy: 34.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.1644484960283655                      ROUGE: {'rouge1': np.float64(0.17757916793615192), 'rouge2': np.float64(0.07620448727352652), 'rougeL': np.float64(0.1644484960283655), 'rougeLsum': np.float64(0.16470207461447817)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 239; Total Samples: 700
Accuracy: 34.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.16566045699758014                      ROUGE: {'rouge1': np.float64(0.17869729642631965), 'rouge2': np.float64(0.07668144370620782), 'rougeL': np.float64(0.16566045699758014), 'rougeLsum': np.float64(0.16600362241654415)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Correct Samples: 231; Total Samples: 700
Accuracy: 33.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.1654506754712067                      ROUGE: {'rouge1': np.float64(0.17901099849059826), 'rouge2': np.float64(0.07680455717980988), 'rougeL': np.float64(0.1654506754712067), 'rougeLsum': np.float64(0.16612037424858467)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Correct Samples: 235; Total Samples: 700
Accuracy: 33.57%
