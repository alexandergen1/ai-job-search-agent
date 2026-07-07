# AI Job Search Agent

A Python CLI and Streamlit web app that researches AI sales and business job
opportunities, identifies relevant roles and companies, writes outreach
messages, and saves the result as a Markdown file.

It uses the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
with the hosted `WebSearchTool` for job search research.

## Features

- Accepts a company, target role, location, or job search query.
- Finds relevant AI Sales, Account Executive, Business Development,
  Partnerships, and Customer Success roles.
- Avoids Software Engineer, Product Manager, and Data Scientist roles.
- Identifies AI use cases and buyer personas to discuss in interviews or
  outreach.
- Suggests Resume/LinkedIn keywords.
- Drafts a short outreach email and LinkedIn message.
- Saves the brief to `job_search/*.md`.
- Provides a Streamlit web interface with a downloadable report.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
$env:OPENAI_API_KEY = "sk-..."
```

You can optionally set a default model:

```powershell
$env:OPENAI_MODEL = "gpt-5.5"
```

## CLI Usage

Run with a job search query:

```powershell
sales-research-agent "AI Sales Account Executive remote"
```

Search by role, industry, and location:

```powershell
sales-research-agent "Partnerships AI automation fintech New York"
```

Choose an output directory:

```powershell
sales-research-agent "customer success manager climate tech" --output-dir ./briefs
```

Override the model:

```powershell
sales-research-agent "Business Development AI agents remote" --model gpt-5.5
```

Print the brief as well as saving it:

```powershell
sales-research-agent "Customer Success AI tools" --print
```

Each run saves a timestamped Markdown file, for example:

```text
job_search/ai-sales-account-executive-remote-20260617-142501.md
```

## Streamlit Usage

Run the web app:

```powershell
streamlit run app.py
```

The app reads `OPENAI_API_KEY` from your environment, asks for a company name
and target role, displays the generated Markdown report, saves it to
`job_search/*.md`, and provides a download button. The default target roles are
AI Sales, Account Executive, Business Development, Partnerships, and Customer
Success.

## Markdown Output

The generated file contains:

- Best-match roles
- Companies to watch
- AI use cases to discuss
- Buyer personas
- Resume/LinkedIn keywords
- Outreach email
- LinkedIn message
- Sources used during research

## Development

Run the module directly without installing the console script:

```powershell
python -m sales_research_agent.cli "AI Sales Account Executive remote" --print
```
