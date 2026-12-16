# AI-Made Summary: AI-37 Survey Response Theme Analyzer

## Summary

The Survey Response Theme Analyzer is a Streamlit app that turns open-ended survey answers into themes, counts and quotes. It uses the Groq API (`openai/gpt-oss-120b`, prompt `assign_v2`) to label themes, and pandas does every count. In my run, 174 answers were grouped into 8 approved themes plus "Other", and every answer was assigned (174 = 174). The largest theme was Facility Maintenance with 28 answers. Personal details are removed before any text goes to the AI. Manual agreement on 20 checked assignments: v1 [TO FILL]%, v2 [TO FILL]%.

## What I verified

- The 174 answers loaded and the "174 assigned = 174 uploaded" check, both read from my own app screenshots.
- The theme counts (28, 27, 24, 21, 20, 19, 18, 12, 5) add up to 174.
- The model name and prompt name match the app's sidebar.
- The summary was written with AI help, then checked line by line against my screenshots. No number was taken from memory.
- **Not yet verified:** the agreement rates for v1 and v2. These need my manual check of 20 assignments, and I will fill them in only from my real result.
