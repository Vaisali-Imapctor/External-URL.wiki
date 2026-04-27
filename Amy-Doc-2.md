In the absence of user-provided test questions (no UAT available), we are constructing a bespoke evaluation dataset by:

Extracting key facts from each authorised source and reverse-engineering the questions a board member would ask
Generating question-answer pairs for each of the 30+ websites and internal documents, organised by theme
Including adversarial and edge case questions to test agent behaviour when information is not available

Dataset format: JSON Lines (JSONL) — the native format accepted by Microsoft Foundry — with fields for query, ground_truth answer, context (source text), and agent response. The dataset is split into two separate files for independent management and upload:
