

interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46413918240848673                      ROUGE: {'rouge1': np.float64(0.5526630187215475), 'rouge2': np.float64(0.33032947961030956), 'rougeL': np.float64(0.46413918240848673), 'rougeLsum': np.float64(0.4645239099162235)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Correct Samples: 353; Total Samples: 700
Accuracy: 50.43%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 375; Total Samples: 700
Accuracy: 53.57%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 11151; rows after: 8658
cols before: 4466; cols after: 2585
tokens before: 1342093; tokens after: 768219
% row pruned: 22.36
% col pruned: 42.12
% tokens pruned: 42.76


SQL execution Accuracy
sql_exec_success: 916
sql_exec_failures: 484
sql_exec_total: 1400
sql_exec_accuracy: 65.43%
sql_exec_example_accuracy: 67.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4582169016357678                      ROUGE: {'rouge1': np.float64(0.5462336685416199), 'rouge2': np.float64(0.32438071315353345), 'rougeL': np.float64(0.4582169016357678), 'rougeLsum': np.float64(0.4585019341852812)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 332; Total Samples: 700
Accuracy: 47.43%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4648726630703846                      ROUGE: {'rouge1': np.float64(0.5536976115771696), 'rouge2': np.float64(0.33047716996754656), 'rougeL': np.float64(0.4648726630703846), 'rougeLsum': np.float64(0.46526635773337016)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 363; Total Samples: 700
Accuracy: 51.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46337468399357984                      ROUGE: {'rouge1': np.float64(0.5529607028975981), 'rouge2': np.float64(0.32977600590855966), 'rougeL': np.float64(0.46337468399357984), 'rougeLsum': np.float64(0.46399176443431445)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 343; Total Samples: 700
Accuracy: 49.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.45514080448935545                      ROUGE: {'rouge1': np.float64(0.5426654477391295), 'rouge2': np.float64(0.3175255390982583), 'rougeL': np.float64(0.45514080448935545), 'rougeLsum': np.float64(0.45594004918243075)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 266; Total Samples: 700
Accuracy: 38.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4637464973352016                      ROUGE: {'rouge1': np.float64(0.5534057030733529), 'rouge2': np.float64(0.3313857060031782), 'rougeL': np.float64(0.4637464973352016), 'rougeLsum': np.float64(0.46455591514379224)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 350; Total Samples: 700
Accuracy: 50.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46375833565515423                      ROUGE: {'rouge1': np.float64(0.5535279645894616), 'rouge2': np.float64(0.33061974437616126), 'rougeL': np.float64(0.46375833565515423), 'rougeLsum': np.float64(0.4644462895330047)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Correct Samples: 348; Total Samples: 700
Accuracy: 49.71%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.464106322218232                      ROUGE: {'rouge1': np.float64(0.5529845932620155), 'rouge2': np.float64(0.33063076681915954), 'rougeL': np.float64(0.464106322218232), 'rougeLsum': np.float64(0.4645458282966754)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output.json
Correct Samples: 354; Total Samples: 700
Accuracy: 50.57%


Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (No Images)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/interleaved_reasoning_output_no_image_reintroduced.json
EM numbers
Correct Samples: 366; Total Samples: 700
Accuracy: 52.29%
LLM as a judge numbers
Correct Samples: N/A; Total Samples: N/A
Accuracy: N/A


Intermediate Pruning Metrics
rows before: 11151; rows after: 8658
cols before: 4466; cols after: 2585
tokens before: 1342093; tokens after: 768219
% row pruned: 22.36
% col pruned: 42.12
% tokens pruned: 42.76


SQL execution Accuracy
sql_exec_success: 916
sql_exec_failures: 484
sql_exec_total: 1400
sql_exec_accuracy: 65.43%
sql_exec_example_accuracy: 67.00%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4582169016357678                      ROUGE: {'rouge1': np.float64(0.5462336685416199), 'rouge2': np.float64(0.32438071315353345), 'rougeL': np.float64(0.4582169016357678), 'rougeLsum': np.float64(0.4585019341852812)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 332; Total Samples: 700
Accuracy: 47.43%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4581792416328091                      ROUGE: {'rouge1': np.float64(0.5463805052335683), 'rouge2': np.float64(0.3246480497731402), 'rougeL': np.float64(0.4581792416328091), 'rougeLsum': np.float64(0.45825536675514716)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_sql_only/interleaved_reasoning_output.json
Correct Samples: 337; Total Samples: 700
Accuracy: 48.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4648726630703846                      ROUGE: {'rouge1': np.float64(0.5536976115771696), 'rouge2': np.float64(0.33047716996754656), 'rougeL': np.float64(0.4648726630703846), 'rougeLsum': np.float64(0.46526635773337016)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 363; Total Samples: 700
Accuracy: 51.86%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46543530630921404                      ROUGE: {'rouge1': np.float64(0.5537542634266814), 'rouge2': np.float64(0.3305003142137538), 'rougeL': np.float64(0.46543530630921404), 'rougeLsum': np.float64(0.46526081398614716)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_semantic_only/interleaved_reasoning_output.json
Correct Samples: 366; Total Samples: 700
Accuracy: 52.29%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46337468399357984                      ROUGE: {'rouge1': np.float64(0.5529607028975981), 'rouge2': np.float64(0.32977600590855966), 'rougeL': np.float64(0.46337468399357984), 'rougeLsum': np.float64(0.46399176443431445)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 343; Total Samples: 700
Accuracy: 49.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4635396260589102                      ROUGE: {'rouge1': np.float64(0.5529689178047206), 'rouge2': np.float64(0.3300531512593068), 'rougeL': np.float64(0.4635396260589102), 'rougeLsum': np.float64(0.4638503510096941)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/column_union/interleaved_reasoning_output.json
Correct Samples: 351; Total Samples: 700
Accuracy: 50.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.45514080448935545                      ROUGE: {'rouge1': np.float64(0.5426654477391295), 'rouge2': np.float64(0.3175255390982583), 'rougeL': np.float64(0.45514080448935545), 'rougeLsum': np.float64(0.45594004918243075)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 266; Total Samples: 700
Accuracy: 38.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4556919675854876                      ROUGE: {'rouge1': np.float64(0.5430254148991482), 'rouge2': np.float64(0.31727508297423396), 'rougeL': np.float64(0.4556919675854876), 'rougeLsum': np.float64(0.45614149176366126)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_sql_only/interleaved_reasoning_output.json
Correct Samples: 260; Total Samples: 700
Accuracy: 37.14%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.4637464973352016                      ROUGE: {'rouge1': np.float64(0.5534057030733529), 'rouge2': np.float64(0.3313857060031782), 'rougeL': np.float64(0.4637464973352016), 'rougeLsum': np.float64(0.46455591514379224)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 350; Total Samples: 700
Accuracy: 50.00%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.463932194313893                      ROUGE: {'rouge1': np.float64(0.5536736965911611), 'rouge2': np.float64(0.331547064305638), 'rougeL': np.float64(0.463932194313893), 'rougeLsum': np.float64(0.4643624253718469)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_semantic_only/interleaved_reasoning_output.json
Correct Samples: 349; Total Samples: 700
Accuracy: 49.86%


## Interleaved - Row -SQL+Semantic(after col sql+semantic pruning) (CAPTR)(images)
interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46375833565515423                      ROUGE: {'rouge1': np.float64(0.5535279645894616), 'rouge2': np.float64(0.33061974437616126), 'rougeL': np.float64(0.46375833565515423), 'rougeLsum': np.float64(0.4644462895330047)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Correct Samples: 348; Total Samples: 700
Accuracy: 49.71%


interleaved_reasoner - fetaqa - VQ (FetaQA)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Total Samples: 700
ROUGE-L: 0.46374728782154906                      ROUGE: {'rouge1': np.float64(0.5541592760482799), 'rouge2': np.float64(0.3310119235250073), 'rougeL': np.float64(0.46374728782154906), 'rougeLsum': np.float64(0.46424576246380045)}


interleaved_reasoner - fetaqa - VQ (LLM-as-a-judge)
File: results/gemma3-mmtabreal-captioned-detailed-interleaved-reasoner/fetaqa_VQ/row_union/interleaved_reasoning_output.json
Correct Samples: 350; Total Samples: 700
Accuracy: 50.00%
