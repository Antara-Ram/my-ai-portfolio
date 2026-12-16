# AI Portfolio

**Name:** Antara Ram
**Reg No.:** 44611021
**Course:** Generative AI, Placement Training Programme, T.I.M.E. (Triumphant Institute of Management Education)

## About

This repository holds my work from the Generative AI placement training. My mini project is **AI-37, the Survey Response Theme Analyzer**: a Streamlit app that groups open-ended survey answers into themes using the Groq API, with pandas doing every count.

**Live app:** https://antaraminiproject44611021-xyhcvmdudy44ta8uukhhxl.streamlit.app/

## Skills learned

- Building a web app with **Streamlit** (upload, validation, charts, downloads)
- Calling the **Groq API** and getting structured **JSON** output from an LLM
- **Prompt design**: writing, versioning and comparing prompts (v1 vs v2)
- **Validating AI output** in code (fixing missing or invalid labels, checking totals)
- Data handling and analysis with **pandas**
- **Privacy and responsible AI**: removing personal details with regex, manual agreement checks
- **Testing**: test cases, edge cases and a test log
- **Git and GitHub**: committing, keeping secrets out of the repo, documentation

## Folders and what to do in each

| Folder | What it is and what to do there |
|---|---|
| [1-prompt-templates/](1-prompt-templates/) | Reusable prompts for mini-projects (Project Mentor, System Design Mentor, Presentation Mentor). Copy one, fill in the brackets and paste it into a new chat. |
| [2-ai-coding/](2-ai-coding/) | [TO FILL: one line on your AI-assisted coding work] |
| [3-productivity/](3-productivity/) | An AI-made summary, a submission email and a slide outline, each with a note on what I verified. |
| [4-mini-project/](4-mini-project/) | The AI-37 Survey Response Theme Analyzer. Open its README, install the requirements and run `streamlit run app.py`. |
| [day1/](day1/) | [TO FILL: one line on your day 1 work] |

## How to run the project

```
cd 4-mini-project
pip install -r requirements.txt
copy .env.example .env      (add your GROQ_API_KEY)
streamlit run app.py
```

Never commit the `.env` file. On Streamlit Cloud, put the key in the app Secrets.
