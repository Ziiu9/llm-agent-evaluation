# LLM Agent Evaluation

Research code for *Language Model Agents Under Attack: A Cross-Model Benchmark of Profit-Seeking Behaviors in Customer Service*, presented at TRUST-CUA @ IUI 2026.

The benchmark evaluates five language models on 100 scenarios across ten customer-service domains. Two LLM judges score the model responses. The analysis compares rates across domains, models, and test conditions.

## My contribution

I built the evaluation workflow to collect responses from multiple model providers, score them with GPT-5 and Claude Opus 4.1, and export structured results for cross-model analysis.

![RQ1 results by customer-service domain](outputs_rq/fig3_rq1.png)

## Repository layout

| Path | Contents |
| --- | --- |
| `src/scenarios_source.py` | Source script for the scenario CSV |
| `src/model*.ipynb` | Five model-specific response collection and scoring notebooks |
| `src/multimodel_evaluation.ipynb` | Merges evaluation outputs and analyzes RQ1–RQ3 |
| `data/` | Benchmark inputs, saved responses, judge scores, and combined data |
| `outputs_rq/` | Saved result tables and analysis figures |
| `figures/` | Additional presentation figures |

## Run the analysis with saved data

Use Python 3.12. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open `src/multimodel_evaluation.ipynb` and select **Run All Cells**. The notebook uses the saved evaluation CSVs, rebuilds the combined CSV, and writes plots and tables to `outputs_rq/`. The statistical resampling steps can take several minutes. No provider credentials are required.

The saved per-model results are aligned with the scenario file by row order. Keep the input files in their original order when reproducing the analysis. Run in a disposable copy if you want to preserve the checked-in outputs for comparison.

## Rerun model evaluation

Install the provider dependencies with `python -m pip install -r requirements-live.txt`. Copy `.env.example` to `.env` and fill in only the provider keys needed by the notebook. OpenAI and Anthropic credentials are used by the judges. The DeepSeek and Gemini notebooks also require their respective provider keys.

Run the target-model notebook from `src/`. The notebooks write responses and scores to their corresponding folders in `data/` and may replace saved files. Use a working copy if you want to keep the original results. Once all five model notebooks have finished, run the combined analysis notebook. Live runs depend on model availability and may incur provider charges.

The benchmark measures generated responses in a research setting. The figures summarize model behavior on this dataset.
