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