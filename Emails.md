Hi,

Hope you are well. I wanted to flag two issues we are encountering during our evaluation runs in Azure AI Foundry for the Digital Board Advisor (DBA) project. We would appreciate your guidance.

1. Custom Evaluator Connection Errors
We have created three custom prompt-based evaluators in the Foundry portal — FinancialFigureAccuracy, ScopeAdherence and SourceCitationCheck. During evaluation runs, all three are consistently returning a Connection error and are not producing any scores.

Could you help us identify the cause and advise on how to resolve this?

2. Invalid Payload Errors on Some Dataset Rows
Some rows in our JSONL evaluation dataset are returning Error code 400 — invalid_payload during agent response generation. We suspect this may be related to the length of the context field in those rows.

Could you confirm the maximum payload size supported per row, and whether there are any best practices for structuring the context field in evaluation datasets?

We are running evaluations against agent version 3 (dba-deepResearchAgent-webSearch:3) in project dbadvisor-dev-01-uks-project.

Please let us know the best way to resolve these. Happy to jump on a call if that would be easier.

Thank you for your support.

Best regards,
Vaisali Sridhar Babu