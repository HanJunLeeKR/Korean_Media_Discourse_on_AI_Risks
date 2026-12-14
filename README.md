# Korean Media Discourse on AI Risks: code and prompts

Replication materials for HanJun Lee and Young-Gil Chae, "Korean Media Discourse on AI Risks: Semantic Chunking, Validation, and Frame Analysis of AI Risk Segments Using LLMs," accepted for publication in *Asian Communication Research*.

## Contents

| Folder | Contents |
|---|---|
| `code/01_pipeline/` | Jupyter notebooks for the original pipeline, in order: (01) Naver News collection, (02) semantic chunking with EXAONE, (03) preprocessing, (04) screening by iterative refinement with GPT-4.1-mini, (05) causal coding (Entity, Intent, Timing), (06) domain coding, and (06-3) subdomain coding, shown for one domain (misinformation) as a representative; the other subdomain notebooks follow the same structure with domain-specific prompts. |
| `figures/` | Figures 1–4 of the article (PNG). |
| `tables/` | CSV files behind Appendix Table A1 (correspondence analysis coordinates), Appendix Table A5 (agreement between model labels and the reviewed and coded labels, by item and category), and the time-series, intent-by-domain, and outlet analyses. |
| `prompts/` | One prompt template per pipeline step (semantic chunking, screening, causal coding, domain coding, and subdomain coding for the misinformation domain), extracted from the notebooks (Korean). File names give the notebook and the variable name. |

## Models and settings

| Step | Model | Access | Settings |
|---|---|---|---|
| Semantic chunking; causal, domain, and subdomain coding | EXAONE-3.5-32B-Instruct (LG AI Research), GGUF, Q4_K_M quantization | LM Studio, OpenAI-compatible local server (model ID `exaone-3.5-32b-instruct`) | temperature = 0; one independent request per segment |
| Screening (iterative refinement) | GPT-4.1-mini (`gpt-4.1-mini`; snapshot `gpt-4.1-mini-2025-04-14`) | OpenAI API | temperature = 0; stop after iteration 1 if confidence > 0.9, otherwise up to two re-evaluations; stop when two successive iterations agree with confidence difference < 0.1; weighted vote with weights exp(0.5 × iteration) |

Python 3.11. The local server address in the notebooks is set to `http://localhost:1234/v1`. The OpenAI key is read from the environment variable `OPENAI_API_KEY`.

## Data availability

The data are not included in this repository. The segment-level codes (N = 26,249 segments) and the daily series (N = 914 days) used in the analyses are available from the corresponding author upon reasonable request. Full article texts and extracted segment texts are not shared because the copyright of the news articles belongs to the outlets.

## License

Code: MIT License. Prompts: CC BY 4.0. Copyright © 2026 HanJun Lee and Young-Gil Chae.
