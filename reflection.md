# Reflection: AI-37 Survey Response Theme Analyzer

Author: Antara Ram (Reg No. 44611021)

## What AI did well

- **Planning:** AI helped me design the system before coding: data flow, which parts use the LLM and which use pandas, error handling and a build order with time per step.
- **Working code fast:** it produced a Streamlit app with CSV validation, privacy cleaning, batched Groq calls, JSON parsing and downloads, so I could spend my time testing instead of starting from a blank file.
- **Theme work inside the app:** with `openai/gpt-oss-120b` and prompt `assign_v2`, the model proposed themes and labelled all 174 answers in batches. The check passed: 174 assigned = 174 uploaded. Only 5 answers (2.9%) ended up in "Other".
- **Documentation:** it drafted the README structure, the test log and the presentation outline, which I then filled in with my own results.

## Where it failed

- **Model name:** the first model ID the app used returned a `404 model_not_found` error on my Groq account. The AI had suggested a default that was not available to me, and I had to list my available models and switch.
- **Missing file:** the app crashed with `ModuleNotFoundError: No module named 'core'` because the code was split into two files and I only had one of them.
- **Wrong assumption about data:** the first draft assumed 180 synthetic rows. My real file had 174 answers, so I corrected the slides and README.
- **Privacy limits:** the regex cleaning removes emails, @handles, phone numbers and titled names, but it can miss plain names. The AI could not fully solve this.
- **It cannot judge its own quality:** the AI's labels need a human check. Agreement from my manual check of 20 assignments: v1 = 85%, v2 = 100%. Did the prompt change help?

  YES, The prompt improvement helped. assign_v1 achieved 85% agreement, while assign_v2 achieved 100% agreement on 20 manually checked assignments. assign_v2 adds two rules: choose the main theme when an answer fits two themes and handle one-word answers correctly. The agreement rate is improved by 15%, showing better consistency and accuracy. The results did not stay the same or get worse; it imporved.

## What I learned

- **Never trust AI output blindly.** The LLM only labels answers. pandas does all counting and checks that the assigned total equals the uploaded total.
- **Model names change.** The model must be a setting I can change, not a hardcoded value.
- **Prompts need explicit rules** for edge cases such as one-word answers and answers that fit two themes.
- **Secrets stay out of Git.** The API key lives in `.env` locally and in Streamlit Secrets when deployed.

## What I will do differently

- Check which models my account can use before choosing one, and keep the model name configurable.
- Run the app after every build step instead of waiting until the end, so errors like the missing file appear early.
- Look at my real dataset first (row count and columns) before writing the project text.
- Do the manual agreement check earlier, so the prompt change is based on measured results and not on a guess.
- Make smaller, more frequent Git commits and keep a clear test log as I go.
- Add stronger name detection, or review a sample of cleaned text by hand, before sending data to an AI.
