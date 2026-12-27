# Zippto Night Owl

Author: Anumodit Shukla ([anumodit740](https://github.com/anumodit740)).

This project helps a grocery-delivery CFO decide whether midnight-to-4-AM delivery should continue. It cleans the supplied data, calculates contribution margin, analyses the free-delivery experiment, and presents the results in a Streamlit dashboard and PDF report.

## How it works

1. `src/cleaning/` converts timestamps to IST, normalises cities, separates refunds and removes duplicate/test rows. Every excluded row is recorded.
2. `sql/` independently calculates the twelve official answers. The pipeline checks them against the Python calculations.
3. `src/economics/` calculates revenue, delivery costs and the full store-night cost, including nights without orders.
4. `src/experiments/` compares all assigned users in the free-delivery and control groups, including users who never ordered.
5. `src/bonus/` and `src/forecasting/` provide explicitly hypothetical scenarios and forecasts.
6. `dashboard/app.py` reads the prepared `dashboard/data/` bundle. Root `app.py` launches that dashboard.

## Run the dashboard

Use Python 3.11:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The dashboard needs no raw data. For Streamlit Community Cloud, select repository `anumodit740/zippto-night-owl`, branch `main`, main file `app.py`, and Python 3.11.

## Rebuild and test

```bash
python -m pip install -r requirements-dev.txt
python src/ingestion/download_raw.py
python run_all.py
python -m pytest -q
python scripts/smoke_dashboard.py --ask
```

Rebuilding overwrites generated reports and dashboard data. Without raw/processed data, the data-dependent tests skip with instructions. The remaining tests run against the bundled results.

## Read the submission

- [Twelve answers and SQL](docs/ANSWERS.md)
- [Data audit](docs/DATA_AUDIT.md)
- [Experiment methodology](docs/EXPERIMENT_METHODOLOGY.md)
- [CFO memo](docs/CFO_MEMO.md)
- [Final PDF report](reports/Zippto_Night_Owl_Final_Report.pdf)
- [AI-use disclosure and verification](docs/AI_JUDGMENT.md)
- [Submission text](docs/SUBMISSION.md)

## Assumptions and limits

Store consolidation assumes demand retention; it is not an observed outcome. The cost sheet supplies no fixed day-operation cost. Only the supplied delivery-fee experiment supports causal fee comparisons. The offline assistant uses fixed SQL patterns and can misinterpret unsupported questions; its existing evaluation is not proof of general question-answering accuracy. Live LLM mode was tested with mocked responses, not a live API.

## Secrets and AI use

No key is required for offline mode. Optional live mode reads `ANTHROPIC_API_KEY` from the environment, a git-ignored `.env`, or Streamlit Secrets. Never commit keys.

AI-assisted development, including Claude Code, is disclosed in [AI_JUDGMENT.md](docs/AI_JUDGMENT.md). This disclosure is retained for the hackathon; AI tools are not listed as project contributors.
