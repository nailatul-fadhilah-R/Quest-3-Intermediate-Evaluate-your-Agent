# NEXLEVR - AI Agent Evaluation

## Overview
This project evaluates an AI agent's performance using a predefined set of 10 test questions. The evaluation measures answer accuracy, response time, token usage, and estimated API cost.

## Features
- **10 Test Cases:** Covers factual knowledge, mathematics, reasoning, data extraction, coding, formatting, and robustness.
- **Tool Integration:** Uses a calculator and date-checking tool.
- **Performance Metrics:** Measures accuracy, execution time, token consumption, and API cost.
- **Automated Evaluation:** Compares agent responses against predefined expected answers.
- **Excel Report:** Generates an evaluation report containing summary metrics, test cases, and detailed results.

## Requirements
- Python 3
- Anthropic API Key
- Required libraries: `anthropic`, `pandas`, `openpyxl`

## How to Run
1. Open `Agent_Evaluation.ipynb` in Google Colab or Jupyter Notebook.
2. Install the required dependencies.
3. Set your Anthropic API key using `ANTHROPIC_API_KEY`.
4. Select the desired Claude model.
5. Run all notebook cells.
6. Review the evaluation results and generated Excel report.

## Output
The evaluation generates `agent_evaluation.xlsx`, containing three worksheets:
- **Summary:** Overall performance metrics.
- **Test Set:** Test questions and expected answers.
- **Results:** Agent responses, evaluation scores, execution time, token usage, and API costs.

## Files
- `Agent_Evaluation.ipynb` – Main evaluation notebook.
- `agent_evaluation.xlsx` – Evaluation results and performance report.

@nexlevr
