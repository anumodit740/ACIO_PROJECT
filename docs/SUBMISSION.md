# Submission text

## What you built (419 characters including line breaks; limit 600)

```text
Cleaned the official delivery data with an audit trail; all 12 SQL answers reconcile with Python.
Night CM is -INR21.52/order; the randomised free-delivery experiment lifts orders 14.85% but reduces variable margin per user.
Built a 15-page Streamlit dashboard, scenario simulator, forecast and offline SQL copilot. Recommendation: charge INR25 and pilot consolidations first. Next: measure retained demand and service.
```

## Submission links

- Repository (root URL): https://github.com/anumodit740/ACIO_PROJECT
- Live dashboard: https://acioproject-2dvcvh5rc3mhggt84tf8xg.streamlit.app/
- Repo report (23 pages): https://github.com/anumodit740/ACIO_PROJECT/blob/main/reports/Zippto_Night_Owl_Final_Report.pdf

Use the repo PDF as the submitted report. Its memo currently spans pages 2–3; the brief requests one page. The separate memo PDF is one page at small type. The report and answer numbers were not edited in this consistency fix.

The repo build has 82 tests with raw/processed data, 15 dashboard pages, 24 data checks, 71 emulated Power BI checks, 23 pipeline steps, and an offline evaluation of 41 questions and 20 SQL attack cases. Live LLM mode is mocked only. Store consolidation assumes 90% retention and is piloted first; the fee change retains the memo's 10% holdout.
