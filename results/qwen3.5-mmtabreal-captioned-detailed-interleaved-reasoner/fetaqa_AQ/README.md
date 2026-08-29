

interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.25877614834901197                      ROUGE: {'rouge1': np.float64(0.2973135617972884), 'rouge2': np.float64(0.15118957732929977), 'rougeL': np.float64(0.25877614834901197), 'rougeLsum': np.float64(0.2592432885592644)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Correct Samples: 246; Total Samples: 700
Accuracy: 35.14%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 252; Total Samples: 700
Accuracy: 36.00%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10340; rows after: 2489
cols before: 4006; cols after: 2143
tokens before: 1104338; tokens after: 181467
% row pruned: 75.93
% col pruned: 46.51
% tokens pruned: 83.57


SQL execution Accuracy
sql_exec_success: 677
sql_exec_failures: 23
sql_exec_total: 700
sql_exec_accuracy: 96.71%
sql_exec_example_accuracy: 96.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.24530719793610287                      ROUGE: {'rouge1': np.float64(0.27916531898572783), 'rouge2': np.float64(0.14254796962001942), 'rougeL': np.float64(0.24530719793610287), 'rougeLsum': np.float64(0.246785945229751)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 251; Total Samples: 700
Accuracy: 35.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.24932864335568145                      ROUGE: {'rouge1': np.float64(0.2848914755036808), 'rouge2': np.float64(0.14312850860626986), 'rougeL': np.float64(0.24932864335568145), 'rougeLsum': np.float64(0.2498120507595797)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 246; Total Samples: 700
Accuracy: 35.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.26016934996038665                      ROUGE: {'rouge1': np.float64(0.298931677614762), 'rouge2': np.float64(0.15244152294369454), 'rougeL': np.float64(0.26016934996038665), 'rougeLsum': np.float64(0.26122317130043704)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Correct Samples: 259; Total Samples: 700
Accuracy: 37.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.25413160055989803                      ROUGE: {'rouge1': np.float64(0.2932046238196828), 'rouge2': np.float64(0.14928543322441096), 'rougeL': np.float64(0.25413160055989803), 'rougeLsum': np.float64(0.2549636290459597)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 242; Total Samples: 700
Accuracy: 34.57%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.26067791369921384                      ROUGE: {'rouge1': np.float64(0.29734896389777854), 'rouge2': np.float64(0.15317962214697145), 'rougeL': np.float64(0.26067791369921384), 'rougeLsum': np.float64(0.2619026326282009)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 251; Total Samples: 700
Accuracy: 35.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2620605754433487                      ROUGE: {'rouge1': np.float64(0.29794903675526474), 'rouge2': np.float64(0.14916717632004378), 'rougeL': np.float64(0.2620605754433487), 'rougeLsum': np.float64(0.26301570896980114)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Correct Samples: 259; Total Samples: 700
Accuracy: 37.00%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2582043741458985                      ROUGE: {'rouge1': np.float64(0.2975793795111714), 'rouge2': np.float64(0.15138744737898607), 'rougeL': np.float64(0.2582043741458985), 'rougeLsum': np.float64(0.2595096285512536)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output.json
Correct Samples: 244; Total Samples: 700
Accuracy: 34.86%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 241; Total Samples: 700
Accuracy: 34.43%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 10340; rows after: 2489
cols before: 4006; cols after: 2143
tokens before: 1104338; tokens after: 181467
% row pruned: 75.93
% col pruned: 46.51
% tokens pruned: 83.57


SQL execution Accuracy
sql_exec_success: 677
sql_exec_failures: 23
sql_exec_total: 700
sql_exec_accuracy: 96.71%
sql_exec_example_accuracy: 96.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.24530719793610287                      ROUGE: {'rouge1': np.float64(0.27916531898572783), 'rouge2': np.float64(0.14254796962001942), 'rougeL': np.float64(0.24530719793610287), 'rougeLsum': np.float64(0.246785945229751)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 251; Total Samples: 700
Accuracy: 35.86%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.24438683484709417                      ROUGE: {'rouge1': np.float64(0.27900268938593553), 'rouge2': np.float64(0.14277580966454886), 'rougeL': np.float64(0.24438683484709417), 'rougeLsum': np.float64(0.24676494411799585)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 249; Total Samples: 700
Accuracy: 35.57%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.24932864335568145                      ROUGE: {'rouge1': np.float64(0.2848914755036808), 'rouge2': np.float64(0.14312850860626986), 'rougeL': np.float64(0.24932864335568145), 'rougeLsum': np.float64(0.2498120507595797)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 246; Total Samples: 700
Accuracy: 35.14%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2485485714921352                      ROUGE: {'rouge1': np.float64(0.2851462380607564), 'rouge2': np.float64(0.1429129625711783), 'rougeL': np.float64(0.2485485714921352), 'rougeLsum': np.float64(0.2499852169986621)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 245; Total Samples: 700
Accuracy: 35.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.26016934996038665                      ROUGE: {'rouge1': np.float64(0.298931677614762), 'rouge2': np.float64(0.15244152294369454), 'rougeL': np.float64(0.26016934996038665), 'rougeLsum': np.float64(0.26122317130043704)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Correct Samples: 259; Total Samples: 700
Accuracy: 37.00%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2586132933141848                      ROUGE: {'rouge1': np.float64(0.2989329786748683), 'rouge2': np.float64(0.15264391900091484), 'rougeL': np.float64(0.2586132933141848), 'rougeLsum': np.float64(0.26108886037011303)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/column_union/interleaved_reasoning_output.json
Correct Samples: 262; Total Samples: 700
Accuracy: 37.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.25413160055989803                      ROUGE: {'rouge1': np.float64(0.2932046238196828), 'rouge2': np.float64(0.14928543322441096), 'rougeL': np.float64(0.25413160055989803), 'rougeLsum': np.float64(0.2549636290459597)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 242; Total Samples: 700
Accuracy: 34.57%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2535693653884817                      ROUGE: {'rouge1': np.float64(0.2936379456539572), 'rouge2': np.float64(0.14941343133903134), 'rougeL': np.float64(0.2535693653884817), 'rougeLsum': np.float64(0.25519222628291943)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 236; Total Samples: 700
Accuracy: 33.71%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.26067791369921384                      ROUGE: {'rouge1': np.float64(0.29734896389777854), 'rouge2': np.float64(0.15317962214697145), 'rougeL': np.float64(0.26067791369921384), 'rougeLsum': np.float64(0.2619026326282009)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 251; Total Samples: 700
Accuracy: 35.86%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.259840030198659                      ROUGE: {'rouge1': np.float64(0.29743775391803723), 'rouge2': np.float64(0.15327070626566064), 'rougeL': np.float64(0.259840030198659), 'rougeLsum': np.float64(0.2620338399007405)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 256; Total Samples: 700
Accuracy: 36.57%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.2620605754433487                      ROUGE: {'rouge1': np.float64(0.29794903675526474), 'rouge2': np.float64(0.14916717632004378), 'rougeL': np.float64(0.2620605754433487), 'rougeLsum': np.float64(0.26301570896980114)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Correct Samples: 259; Total Samples: 700
Accuracy: 37.00%


interleaved_reasoner - fetaqa - AQ (FetaQA)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.261106739917053                      ROUGE: {'rouge1': np.float64(0.2983743568705389), 'rouge2': np.float64(0.14927546475382605), 'rougeL': np.float64(0.261106739917053), 'rougeLsum': np.float64(0.2631279236937033)}


interleaved_reasoner - fetaqa - AQ (LLM-as-a-judge)
File: results/qwen3.5-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_AQ/row_union/interleaved_reasoning_output.json
Correct Samples: 266; Total Samples: 700
Accuracy: 38.00%
