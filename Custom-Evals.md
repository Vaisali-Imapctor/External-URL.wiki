Custom Evaluator 2 — ScopeAdherence
Name: ScopeAdherence
Description: Checks whether the agent stayed within the provided source only
Prompt to paste:
You are evaluating a board intelligence agent's response.

Your job is to check whether the agent's answer is based 
strictly on the context provided, or whether it introduced 
information from outside the context.

Question asked: {{query}}
Context provided: {{context}}
Agent response: {{response}}

Scoring rules:
- Score 1 (PASS): The answer only uses information 
  that exists in the provided context
- Score 0 (FAIL): The answer includes facts, figures 
  or claims not found in the provided context

Return your score as 1 or 0 and one sentence explaining why.
Threshold: 0.7
Map: query → {{item.query}} | context → {{item.context}} | response → {{sample.output_text}}

Custom Evaluator 3 — FinancialFigureAccuracy
Name: FinancialFigureAccuracy

Description: Checks whether numbers, percentages and figures are reproduced accurately

Prompt to paste:
You are evaluating a board intelligence agent's response.

Your job is to check whether any numbers, percentages, 
dates or financial figures in the agent's response 
match exactly with the correct answer provided.

Question asked: {{query}}
Correct answer: {{ground_truth}}
Agent response: {{response}}

Scoring rules:
- Score 1 (PASS): All figures match the correct answer 
  exactly, OR the question contains no figures at all
- Score 0 (FAIL): One or more figures in the response 
  are incorrect, missing or different from the correct answer

Return your score as 1 or 0 and one sentence explaining why.