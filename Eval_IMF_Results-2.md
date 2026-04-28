2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Starting evaluation for run ID: evalrun_6d658427a08246fbb9f1b59794e01329
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | SessionPoller initialized with environment identifier: 659dc76b-cd59-4da1-9331-d4f776984e9f
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | HTTP client: httpx (shared)
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully retrieved access token for session polling
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Starting session polling for identifier: /evaluation/keepalive/evalrun_6d658427a08246fbb9f1b59794e01329?identifier=eval6cfbaa94877e4fd484beff0ea3ff8f27-3
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling started successfully
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | inspect_ai check: is_inspect_ai=False, evaluator_keys=['ToolCallSuccessEvaluator', 'ToolSelection', 'ToolOutputUtilization', 'ToolInputAccuracy', 'ToolCallAccuracy', 'TaskCompletion', 'TaskAdherence', 'Relevance', 'IntentResolution', 'Groundedness', 'Fluency', 'Coherence', 'FinancialFigureAccuracy', 'ScopeAdherence', 'SourceCitationCheck', 'Similarity']
2026-04-28 15:56:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'dbadvisor-6d127165-958c-51a0-9387-80d174a5f47a':
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: Eval_URL_IMF_2026-04-28T15_07_40_836Z.jsonl
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'Eval_URL_IMF_2026-04-28T15_07_40_836Z.jsonl' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/Eval_URL_IMF_2026-04-28T15_07_40_836Z.jsonl'.
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Dataset file 'evalrun_6d658427a08246fbb9f1b59794e01329/Eval_URL_IMF_2026-04-28T15_07_40_836Z.jsonl' (jsonl) contains 12 lines.
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Download dataset status success for name Eval_URL_IMF version 1 for run evalrun_6d658427a08246fbb9f1b59794e01329 in 0.41 seconds.
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloaded dataset for run ID: evalrun_6d658427a08246fbb9f1b59794e01329 with input path: evalrun_6d658427a08246fbb9f1b59794e01329/Eval_URL_IMF_2026-04-28T15_07_40_836Z.jsonl
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Getting eval metadata for eval_6cfbaa94877e4fd484beff0ea3ff8f27 at https://dbadvisor-dev-01-uks-resource.cognitiveservices.azure.com/api/projects/dbadvisor-dev-01-uks-project/openai/evals/eval_6cfbaa94877e4fd484beff0ea3ff8f27?api-version=2025-11-15-preview.
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.tool_call_success from registry azureml
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.tool_call_success, version: 5
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.tool_call_success
2026-04-28 15:56:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.tool_call_success version 5 in BuiltinCodeEvaluator...
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-52577b96-0857-5a59-9839-5e4eebc09486':
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_call_success.py'.
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _tool_call_success.py
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_tool_call_success.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_call_success.py'.
2026-04-28 15:56:59 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: tool_call_success.prompty
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'tool_call_success.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/tool_call_success.prompty'.
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/tool_call_success.prompty
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.tool_call_success.py
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.tool_call_success.py
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.tool_call_success_module
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: ToolCallSuccessEvaluator
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating ToolCallSuccessEvaluator with 3 initialization parameters
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class ToolCallSuccessEvaluator from downloaded builtin.tool_call_success.py
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.tool_selection from registry azureml
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.tool_selection, version: 7
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.tool_selection
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.tool_selection version 7 in BuiltinCodeEvaluator...
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-b79a95b8-0b17-5f95-b28e-abb407ba15db':
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_selection.py'.
2026-04-28 15:57:00 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _tool_selection.py
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_tool_selection.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_selection.py'.
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: tool_selection.prompty
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'tool_selection.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/tool_selection.prompty'.
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/tool_selection.prompty
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.tool_selection.py
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.tool_selection.py
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.tool_selection_module
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: ToolSelectionEvaluator
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating ToolSelectionEvaluator with 3 initialization parameters
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class ToolSelectionEvaluator from downloaded builtin.tool_selection.py
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.tool_output_utilization from registry azureml
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.tool_output_utilization, version: 4
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.tool_output_utilization
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.tool_output_utilization version 4 in BuiltinCodeEvaluator...
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:01 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-5c387a5e-9547-5fb5-a7bf-2666d3ef778e':
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_output_utilization.py'.
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _tool_output_utilization.py
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_tool_output_utilization.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_output_utilization.py'.
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: tool_output_utilization.prompty
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'tool_output_utilization.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/tool_output_utilization.prompty'.
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/tool_output_utilization.prompty
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.tool_output_utilization.py
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.tool_output_utilization.py
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.tool_output_utilization_module
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: ToolOutputUtilizationEvaluator
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating ToolOutputUtilizationEvaluator with 3 initialization parameters
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class ToolOutputUtilizationEvaluator from downloaded builtin.tool_output_utilization.py
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.tool_input_accuracy from registry azureml
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.tool_input_accuracy, version: 9
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.tool_input_accuracy
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.tool_input_accuracy version 9 in BuiltinCodeEvaluator...
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:02 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-4f868846-0489-59f9-b35c-64cfc884af68':
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_input_accuracy.py'.
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _tool_input_accuracy.py
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_tool_input_accuracy.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_input_accuracy.py'.
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: tool_input_accuracy.prompty
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'tool_input_accuracy.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/tool_input_accuracy.prompty'.
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/tool_input_accuracy.prompty
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.tool_input_accuracy.py
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.tool_input_accuracy.py
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.tool_input_accuracy_module
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: ToolInputAccuracyEvaluator
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating ToolInputAccuracyEvaluator with 3 initialization parameters
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class ToolInputAccuracyEvaluator from downloaded builtin.tool_input_accuracy.py
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.tool_call_accuracy from registry azureml
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.tool_call_accuracy, version: 7
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.tool_call_accuracy
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.tool_call_accuracy version 7 in BuiltinCodeEvaluator...
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:03 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-788a3f9f-8ff8-51b7-a5a2-76ecd7db8560':
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_call_accuracy.py'.
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _tool_call_accuracy.py
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_tool_call_accuracy.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.tool_call_accuracy.py'.
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: tool_call_accuracy.prompty
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'tool_call_accuracy.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/tool_call_accuracy.prompty'.
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/tool_call_accuracy.prompty
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.tool_call_accuracy.py
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.tool_call_accuracy.py
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.tool_call_accuracy_module
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: ToolCallAccuracyEvaluator
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating ToolCallAccuracyEvaluator with 4 initialization parameters
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class ToolCallAccuracyEvaluator from downloaded builtin.tool_call_accuracy.py
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.task_completion from registry azureml
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.task_completion, version: 7
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.task_completion
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.task_completion version 7 in BuiltinCodeEvaluator...
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:04 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-f41c96fc-ac5c-5c03-8a54-f4c2e9e0ce78':
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.task_completion.py'.
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _task_completion.py
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_task_completion.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.task_completion.py'.
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: task_completion.prompty
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'task_completion.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/task_completion.prompty'.
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/task_completion.prompty
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.task_completion.py
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.task_completion.py
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.task_completion_module
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: TaskCompletionEvaluator
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating TaskCompletionEvaluator with 3 initialization parameters
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class TaskCompletionEvaluator from downloaded builtin.task_completion.py
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.task_adherence from registry azureml
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.task_adherence, version: 7
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.task_adherence
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.task_adherence version 7 in BuiltinCodeEvaluator...
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:05 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-d66d9f62-7b9d-5cbc-a9a4-1fc927cb51ca':
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.task_adherence.py'.
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _task_adherence.py
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_task_adherence.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.task_adherence.py'.
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: task_adherence.prompty
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'task_adherence.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/task_adherence.prompty'.
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/task_adherence.prompty
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.task_adherence.py
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.task_adherence.py
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.task_adherence_module
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: TaskAdherenceEvaluator
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating TaskAdherenceEvaluator with 4 initialization parameters
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class TaskAdherenceEvaluator from downloaded builtin.task_adherence.py
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.relevance from registry azureml
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.relevance, version: 8
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.relevance
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.relevance version 8 in BuiltinCodeEvaluator...
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:06 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-cb4f1d74-23b3-5fc1-bf83-275a7ef3d56e':
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.relevance.py'.
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _relevance.py
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_relevance.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.relevance.py'.
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: relevance.prompty
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'relevance.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/relevance.prompty'.
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/relevance.prompty
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.relevance.py
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.relevance.py
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.relevance_module
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: RelevanceEvaluator
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating RelevanceEvaluator with 4 initialization parameters
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class RelevanceEvaluator from downloaded builtin.relevance.py
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.intent_resolution from registry azureml
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.intent_resolution, version: 5
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.intent_resolution
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.intent_resolution version 5 in BuiltinCodeEvaluator...
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-49149424-9512-555a-ad39-666824658a0c':
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.intent_resolution.py'.
2026-04-28 15:57:07 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _intent_resolution.py
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_intent_resolution.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.intent_resolution.py'.
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: intent_resolution.prompty
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'intent_resolution.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/intent_resolution.prompty'.
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/intent_resolution.prompty
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.intent_resolution.py
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.intent_resolution.py
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.intent_resolution_module
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: IntentResolutionEvaluator
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating IntentResolutionEvaluator with 4 initialization parameters
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class IntentResolutionEvaluator from downloaded builtin.intent_resolution.py
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.groundedness from registry azureml
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.groundedness, version: 8
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.groundedness
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.groundedness version 8 in BuiltinCodeEvaluator...
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-be37934e-333a-592a-94ab-633a33169bc9':
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.groundedness.py'.
2026-04-28 15:57:08 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _groundedness.py
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_groundedness.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.groundedness.py'.
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: groundedness_with_query.prompty
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'groundedness_with_query.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/groundedness_with_query.prompty'.
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: groundedness_without_query.prompty
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'groundedness_without_query.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/groundedness_without_query.prompty'.
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/groundedness_without_query.prompty
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.groundedness.py
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.groundedness.py
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.groundedness_module
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: GroundednessEvaluator
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating GroundednessEvaluator with 4 initialization parameters
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class GroundednessEvaluator from downloaded builtin.groundedness.py
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.fluency from registry azureml
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.fluency, version: 5
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.fluency
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.fluency version 5 in BuiltinCodeEvaluator...
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-a5033e87-7e84-5f5f-a61c-13d60286d57a':
2026-04-28 15:57:09 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.fluency.py'.
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _fluency.py
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_fluency.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.fluency.py'.
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: fluency.prompty
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'fluency.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/fluency.prompty'.
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/fluency.prompty
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.fluency.py
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.fluency.py
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.fluency_module
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: FluencyEvaluator
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating FluencyEvaluator with 4 initialization parameters
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class FluencyEvaluator from downloaded builtin.fluency.py
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.coherence from registry azureml
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.coherence, version: 4
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.coherence
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.coherence version 4 in BuiltinCodeEvaluator...
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-f146e6ca-c385-518b-adb9-7fb72b4f270a':
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: __init__.py
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '__init__.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.coherence.py'.
2026-04-28 15:57:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _coherence.py
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_coherence.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.coherence.py'.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: coherence.prompty
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'coherence.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/coherence.prompty'.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/coherence.prompty
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.coherence.py
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.coherence.py
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.coherence_module
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: CoherenceEvaluator
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating CoherenceEvaluator with 4 initialization parameters
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class CoherenceEvaluator from downloaded builtin.coherence.py
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing Custom Foundry evaluator Financial_Figure_Accuracy from account dbadvisor-dev-01-uks-resource, project dbadvisor-dev-01-uks-project
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Fetching custom evaluator details for Financial_Figure_Accuracy...
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: Financial_Figure_Accuracy, version: 1
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Custom evaluator type: prompt
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Processing custom prompt-based evaluator: Financial_Figure_Accuracy
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing PromptEvaluator or PromptyEvaluator based on prompt text format
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Metric missing max_value, using fallback threshold: 3
2026-04-28 15:57:11 | WARNING  | evalrun_6d658427a08246fbb9f1b59794e01329 | Failed to load as Prompty template: (UserError) Illegal formatting of prompty. The prompt file is in markdown format and can be divided into two parts, the first part is in YAML format and contains connection and model information. The second part is the prompt template.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using api_key for authentication.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing Custom Foundry evaluator Scope_Adherenc from account dbadvisor-dev-01-uks-resource, project dbadvisor-dev-01-uks-project
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Fetching custom evaluator details for Scope_Adherenc...
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: Scope_Adherenc, version: 1
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Custom evaluator type: prompt
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Processing custom prompt-based evaluator: Scope_Adherenc
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing PromptEvaluator or PromptyEvaluator based on prompt text format
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Metric missing max_value, using fallback threshold: 3
2026-04-28 15:57:11 | WARNING  | evalrun_6d658427a08246fbb9f1b59794e01329 | Failed to load as Prompty template: (UserError) Illegal formatting of prompty. The prompt file is in markdown format and can be divided into two parts, the first part is in YAML format and contains connection and model information. The second part is the prompt template.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using api_key for authentication.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing Custom Foundry evaluator Source_Citation_Check from account dbadvisor-dev-01-uks-resource, project dbadvisor-dev-01-uks-project
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Fetching custom evaluator details for Source_Citation_Check...
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: Source_Citation_Check, version: 2
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Custom evaluator type: prompt
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Processing custom prompt-based evaluator: Source_Citation_Check
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing PromptEvaluator or PromptyEvaluator based on prompt text format
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Metric missing max_value, using fallback threshold: 3
2026-04-28 15:57:11 | WARNING  | evalrun_6d658427a08246fbb9f1b59794e01329 | Failed to load as Prompty template: (UserError) Illegal formatting of prompty. The prompt file is in markdown format and can be divided into two parts, the first part is in YAML format and contains connection and model information. The second part is the prompt template.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using api_key for authentication.
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Initializing AzureML evaluator builtin.similarity from registry azureml
2026-04-28 15:57:11 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Get custom foundry evaluator with name: builtin.similarity, version: 3
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Evaluator subtype: code
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Using blob-based code for evaluator: builtin.similarity
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Downloading evaluator asset files for builtin.similarity version 3 in BuiltinCodeEvaluator...
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Listing and downloading blobs in container 'azureml-085c5fed-456e-5dc9-af33-e7daee0b2853':
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: _similarity.py
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob '_similarity.py' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/builtin.similarity.py'.
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | - Downloading blob: similarity.prompty
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Blob 'similarity.prompty' downloaded successfully as 'evalrun_6d658427a08246fbb9f1b59794e01329/similarity.prompty'.
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully downloaded files to: evalrun_6d658427a08246fbb9f1b59794e01329/similarity.prompty
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Found expected Python file: builtin.similarity.py
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loading Python module from: builtin.similarity.py
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully executed module: builtin.similarity_module
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Selected evaluator class: SimilarityEvaluator
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Adding credentials...
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Instantiating SimilarityEvaluator with 4 initialization parameters
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Init parameter keys: ['threshold', 'is_reasoning_model', 'model_config', 'credential']
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully loaded and instantiated evaluator class SimilarityEvaluator from downloaded builtin.similarity.py
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Execution path: foundry | Foundry evaluators: 16 | OpenAI graders: 0
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for ToolCallSuccessEvaluator: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'tool_call_success': {'type': 'boolean', 'desirable_direction': 'increase', 'min_value': 0.0, 'max_value': 1.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.tool_call_success/versions/5
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for ToolSelection: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'tool_selection': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 0.0, 'max_value': 1.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.tool_selection/versions/7
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for ToolOutputUtilization: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'tool_output_utilization': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 0.0, 'max_value': 1.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.tool_output_utilization/versions/4
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for ToolInputAccuracy: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'tool_input_accuracy': {'type': 'boolean', 'desirable_direction': 'increase', 'min_value': 0.0, 'max_value': 1.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.tool_input_accuracy/versions/9
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for ToolCallAccuracy: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'tool_call_accuracy': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.tool_call_accuracy/versions/7
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for TaskCompletion: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'task_completion': {'type': 'boolean', 'desirable_direction': 'increase', 'min_value': 0.0, 'max_value': 1.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.task_completion/versions/7
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for TaskAdherence: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'task_adherence': {'type': 'boolean', 'desirable_direction': 'increase', 'min_value': None, 'max_value': None}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.task_adherence/versions/7
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for Relevance: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'relevance': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.relevance/versions/8
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for IntentResolution: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'intent_resolution': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.intent_resolution/versions/5
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for Groundedness: {'query': '${data.query}', 'response': '${data.sample.output_items}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'groundedness': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.groundedness/versions/8
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for Fluency: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'fluency': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.fluency/versions/5
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for Coherence: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'coherence': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.coherence/versions/4
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for FinancialFigureAccuracy: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'prompt', 'metrics': {'Financial_Figure_Accuracy': {'type': 'boolean', 'desirable_direction': 'decrease', 'min_value': None, 'max_value': None}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureai://accounts/dbadvisor-dev-01-uks-resource/projects/dbadvisor-dev-01-uks-project/evaluators/Financial_Figure_Accuracy/versions/1
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for ScopeAdherence: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'prompt', 'metrics': {'Scope_Adherenc': {'type': 'boolean', 'desirable_direction': 'decrease', 'min_value': None, 'max_value': None}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureai://accounts/dbadvisor-dev-01-uks-resource/projects/dbadvisor-dev-01-uks-project/evaluators/Scope_Adherenc/versions/1
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for SourceCitationCheck: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'prompt', 'metrics': {'Source_Citation_Check': {'type': 'boolean', 'desirable_direction': 'decrease', 'min_value': None, 'max_value': None}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureai://accounts/dbadvisor-dev-01-uks-resource/projects/dbadvisor-dev-01-uks-project/evaluators/Source_Citation_Check/versions/2
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | dataMapping provided for Similarity: {'query': '${data.query}', 'response': '${data.sample.output_text}', 'context': '${data.context}', 'ground_truth': '${data.ground_truth}', 'tool_calls': '${data.sample.tool_calls}', 'tool_definitions': '${data.sample.tool_definitions}'}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorDefinition provided: {'type': 'code', 'metrics': {'similarity': {'type': 'ordinal', 'desirable_direction': 'increase', 'min_value': 1.0, 'max_value': 5.0}}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | evaluatorId provided: azureml://registries/azureml/evaluators/builtin.similarity/versions/3
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Running evaluation target:
{'type': 'AzureAIAgent', 'name': 'dba-deepResearchAgent-webSearch', 'version': '3', 'tool_descriptions': [], 'input_messages': {'type': 'template', 'template': [{'role': 'user', 'content': 'You are a board intelligence assistant.\nUse the context below to answer the question accurately.\n\nContext: {{item.context}}\n\nQuestion: {{item.query}}', 'type': 'message'}]}}
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Loaded input file: Eval_URL_IMF_2026-04-28T15_07_40_836Z.jsonl
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | [evalrun_6d658427a08246fbb9f1b59794e01329] Generating response for AzureAIAgentTarget evaluation target...
2026-04-28 15:57:12 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 15:57:40 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully generated response from agent: resp_cb4c741b3f6159220069f0d8d9c5508190a5d24a074c645e2b
2026-04-28 15:58:53 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: 2057417a3bad521483db2c2f870e8c1f]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': '2057417a3bad521483db2c2f870e8c1f'}}}
2026-04-28 15:58:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 16:00:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully generated response from agent: resp_b6c50fb7680c5fcc0069f0d93d6bc88190ab4f18978a23e767
2026-04-28 16:00:31 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully generated response from agent: resp_2ad803165ad1a5d80069f0d98a8eb48190a26c8202c7331acf
2026-04-28 16:00:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 16:01:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: 2eee2084b63b68f4b5932eb55c228f17]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': '2eee2084b63b68f4b5932eb55c228f17'}}}
2026-04-28 16:02:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 16:03:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: 02ad11038b587e4dfd5973c2a0e1334c]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': '02ad11038b587e4dfd5973c2a0e1334c'}}}
2026-04-28 16:04:10 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully generated response from agent: resp_28b9182d099a236a0069f0da618e3c8190ae7488042d752c44
2026-04-28 16:04:57 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 16:05:37 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: 822accb9bbf0e03c5a45ffb59bfe9650]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': '822accb9bbf0e03c5a45ffb59bfe9650'}}}
2026-04-28 16:06:52 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: ce870bc92ef135779d992620d196bf64]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': 'ce870bc92ef135779d992620d196bf64'}}}
2026-04-28 16:06:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 16:08:16 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: 56101dccd2e388d14b68ee79ee6dcb8a]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': '56101dccd2e388d14b68ee79ee6dcb8a'}}}
2026-04-28 16:08:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Session polling request completed with status code: 200
2026-04-28 16:09:07 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during agent response generation: Error code: 400 - {'error': {'code': 'invalid_payload', 'message': 'Invalid request payload. [Request ID: eaa379f4014e63f878ac57304bc5e2e2]', 'type': 'invalid_request_error', 'details': [], 'additionalInfo': {'request_id': 'eaa379f4014e63f878ac57304bc5e2e2'}}}
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successfully generated response from agent: resp_8dd69dff819c18fa0069f0dba42a408190b0c2721697d2de7d
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Completed generating responses for evaluation target, saving to output file...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Saved updated DataFrame to /app/evalrun_6d658427a08246fbb9f1b59794e01329/Eval_URL_IMF_2026-04-28T15_07_40_836Z_output.jsonl
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Execute evaluators with evaluators: ['ToolCallSuccessEvaluator', 'ToolSelection', 'ToolOutputUtilization', 'ToolInputAccuracy', 'ToolCallAccuracy', 'TaskCompletion', 'TaskAdherence', 'Relevance', 'IntentResolution', 'Groundedness', 'Fluency', 'Coherence', 'FinancialFigureAccuracy', 'ScopeAdherence', 'SourceCitationCheck', 'Similarity']
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) web_search tool call is currently not supported for ToolInputAccuracyEvaluator evaluator.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) web_search tool call is currently not supported for ToolCallAccuracyEvaluator evaluator.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallAccuracyEvaluator...
2026-04-28 16:09:39 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:39 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolInputAccuracyEvaluator...
2026-04-28 16:09:40 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:40 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) web_search tool call is currently not supported for ToolOutputUtilizationEvaluator evaluator.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) web_search tool call is currently not supported for ToolCallSuccessEvaluator evaluator.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:41 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:41 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:42 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:42 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:42 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) web_search tool call is currently not supported for GroundednessEvaluator evaluator.
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:42 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:42 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:42 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:43 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Tool definitions input is required but not provided.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolSelectionEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:44 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:44 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:46 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:46 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:46 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:46 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolCallSuccessEvaluator...
2026-04-28 16:09:46 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on ToolOutputUtilizationEvaluator...
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on IntentResolutionEvaluator...
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on RelevanceEvaluator...
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:47 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:47 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:48 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:48 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on GroundednessEvaluator...
2026-04-28 16:09:49 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: Connection error.
2026-04-28 16:09:50 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:50 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:50 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:50 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:50 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:50 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:50 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:51 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:51 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:51 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:51 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:51 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:51 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskAdherenceEvaluator...
2026-04-28 16:09:52 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:52 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:52 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:52 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:52 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:52 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:52 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:52 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:52 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response list cannot be empty.
2026-04-28 16:09:52 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on TaskCompletionEvaluator...
2026-04-28 16:09:53 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:53 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:53 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:53 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:53 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Either 'conversation' or individual inputs must be provided. 'response' is missing.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on SimilarityEvaluator...
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on CoherenceEvaluator...
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:54 | ERROR    | evalrun_6d658427a08246fbb9f1b59794e01329 | Error during evaluation: (UserError) Response is a required input and cannot be None.
2026-04-28 16:09:54 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Calling evaluator method on FluencyEvaluator...
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Completed evaluation SDK execution for evalrun_6d658427a08246fbb9f1b59794e01329 in 780.18 seconds.
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Start pending upload for evaluationResult
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | start_upload_url: https://dbadvisor-dev-01-uks-resource.cognitiveservices.azure.com/api/projects/dbadvisor-dev-01-uks-project/evaluationresults/eval-result-evalrun_6d658427a08246fbb9f1b59794e01329-KHYX/versions/1/startPendingUpload?api-version=2025-05-01
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Successful response received with status: 200
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Uploading to Azure Storage as blob: /app/evalrun_6d658427a08246fbb9f1b59794e01329/eval_results/results.jsonl
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | File 'results.jsonl' uploaded successfully. Response: {'etag': '"0x8DEA5409873A097"', 'last_modified': datetime.datetime(2026, 4, 28, 16, 9, 58, tzinfo=datetime.timezone.utc), 'content_md5': bytearray(b'P\x1f\x8b\xad\x829<\xf2\xab\xb1U\xed\x16\xef\x1dp'), 'client_request_id': 'b42dfd1e-431c-11f1-9fd1-f250d1088d94', 'request_id': '503f7e3b-d01e-007b-4a29-d7425a000000', 'version': '2025-01-05', 'version_id': None, 'date': datetime.datetime(2026, 4, 28, 16, 9, 58, tzinfo=datetime.timezone.utc), 'request_server_encrypted': True, 'encryption_key_sha256': None, 'encryption_scope': None, 'structured_body': None}
2026-04-28 16:09:58 | INFO     | evalrun_6d658427a08246fbb9f1b59794e01329 | Uploading to Azure Storage as blob: /app/evalrun_6d658427a08246fbb9f1b59794e01329/eval_results/user_logs.txt
