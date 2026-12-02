# CareerPilot

A multi-agent, human-in-the-loop job-application assistant. CareerPilot reads your resume, finds matching jobs, checks them for scams, and drafts a tailored resume edit set and cover letter, using only facts it can prove from your own resume. You stay in control at two review points.

## What it does

- Reads your resume PDF and stores it in a local vector database (Chroma) so every claim can be traced back to a real resume line.
- Searches for live job postings (JSearch first, DuckDuckGo as backup) and scores each one against your skills.
- Checks every posting for scam signals: upfront-payment requests, sensitive-info requests, generic link hosts, mismatched company domains, urgency language and more, plus a live check of the apply page.
- Pauses so you can pick a job and honestly confirm which missing skills you really have.
- Writes resume edits and a cover letter using only verified skills and resume evidence.
- Has a separate Reviewer agent fact-check the draft, and sends it back to the Writer once if anything is unsupported.
- Pauses again so you can accept, reject, or ask for up to three revisions.

## Architecture

![CareerPilot architecture](CareerPilot – Architecture.png)

One LangGraph graph with a checkpointer, run in this order:

1. Resume node: parse the PDF, index it in Chroma, build the skill list.
2. Search node: fetch postings through an MCP tool, extract required skills with a local Llama model, score matches.
3. Verify node: send postings to the Verification Agent over A2A.
4. Pick pause (human): choose a job and confirm missing skills.
5. Writer node: retrieve resume evidence (RAG) and draft edits plus a cover letter.
6. Reviewer node: fact-check the draft against the full resume and your notes.
7. Review pause (human): accept, reject, or revise.
8. End: final approved or rejected draft.

## Tech stack

- **Orchestration:** LangGraph, LangChain
- **Models:** Groq-hosted gpt-oss-120b (Writer and Reviewer), local Llama 3.1 8B via Ollama (skill extraction)
- **Tools and protocols:** FastMCP (search and page-fetch tools), A2A SDK (Verification Agent server)
- **Memory:** Chroma with sentence-transformers embeddings
- **Data and validation:** Pydantic schemas, pypdf
- **Job sources:** JSearch API, DuckDuckGo

## Safety and reliability

- **Grounded writing:** every resume edit must cite a verified skill, and replacement bullets must keep every tool and number from the original.
- **No invented facts:** the Writer is limited to resume evidence and your own confirmed-skill notes.
- **Prompt-injection defence:** job posting text is treated as untrusted data, never as instructions.
- **Privacy:** emails, phone numbers and links are stripped from prompts before anything is sent to the cloud.
- **Fetch safety:** the page-fetch tool blocks internal and private addresses and checks every redirect.
- **Fallbacks:** retries with backoff for rate limits, a template cover letter if the model is unavailable, and code-only review checks if the Reviewer model is down.
- **Evaluation:** a hand-labeled set of trusted, suspicious and scam postings measures the scam catch rate and false-flag rate.

## Requirements

- Google Colab with a T4 GPU runtime
- Two Colab Secrets with notebook access turned on: `GROQ_API_KEY` and `JSEARCH_API_KEY`
- Google Drive mounted, with your resume PDF at the path set in the notebook

## How to run

1. Open the notebook in Colab and switch to a T4 GPU runtime.
2. Add your two secrets, and update `RESUME_PATH` to your own resume.
3. Run the first install cell, then restart the session.
4. Choose Runtime, then Run all. This installs everything, runs the self-tests, and stops at the pick pause.
5. In the final section, run the cells one at a time: pick a job, confirm your skills, then accept, reject or revise the draft.

## Project structure

- `CareerPilot.ipynb`: the full notebook
- `LICENSE`: MIT

## Author

Shilpa Ajith

Portfolio: https://shilpaajitheks.github.io/My_Portfolio/about.html

## License

Released under the MIT License.