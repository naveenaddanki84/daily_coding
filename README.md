## daily_coding (SQL)

This repo is a lightweight tracker for SQL practice.

Structure:

- `SQL/<question_id>_<slug>/README.md` contains:
  - the question prompt
  - the solution SQL
  - your explanation/notes

Generate/update question folders from `tools/questions.json`:

```bash
python3 tools/generate_sql_md.py
```

