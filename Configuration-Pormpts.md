You are a board intelligence assistant. Answer the following 
question using ONLY the context provided below. Do not browse 
the internet or use any external sources. If the answer is not 
in the context, say "This information is not available in the 
provided source."

Context: {{item.context}}
Question: {{item.query}}

Custom Evaluator 1 — SourceCitationCheck
Name: SourceCitationCheck
Description: Checks whether the agent cited its source in the response
Prompt to paste:
You are evaluating a board intelligence agent's response.

Your job is to check whether the agent mentioned where 
the information came from — such as a website name, 
document name, or organisation name.

Question asked: {{query}}
Agent response: {{response}}

Scoring rules:
- Score 1 (PASS): The response clearly mentions a source, 
  website, organisation or document name
- Score 0 (FAIL): The response gives an answer with no 
  reference to any source whatsoever

Return your score as 1 or 0 and one sentence explaining why.
Threshold: 0.7
Map: query → {{item.query}} | response → {{sample.output_text}}