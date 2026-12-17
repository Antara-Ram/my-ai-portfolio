# Prompt 01: 

**Task:** Explain how javelin sport works for young students.

## Weak prompt (before)
```
paste the original prompt here
```
1. get a simple explanation of how stok market works for first year students.
weak prompt :explain about javelin sport.

## Improved prompt (after)
```
ROLE: You are an experienced javelin athlete who has been competing in the sport for the past 10 years.
TASK: Share your real competition mindset, training experience, and how a javelin throw comes together from start to finish.
CONTEXT: You are speaking at a school sports day to young aspiring athletes who have only seen javelin on TV and wonder what it feels like on the field.
INSTRUCTIONS / CONSTRAINTS: Maximum 500 words. Keep all technical terms simple and relatable. 
                            Do not give medical advice or promote specific gear brands.
FORMAT / AUDIENCE / TONE: One short paragraph, then 4 bullet points (javelin, runway, throw, foul). Inspiring, authentic, firsthand athlete tone.
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 5 | 4 | 5 | 4 |
| ChatGPT | after | 4 | 4 | 3 | 4 |
| Gemini | before | 4 | 2 | 3 | 3 |
| Gemini | after | 3 | 1 | 3 | 1 |
| Claude | before | 3 | 1 | 2 | 3 |
| Claude | after | 4 | 2 | 3 | 2 |
| Copilot | before | 4 | 5 | 4 | 3 |
| Copilot | after | 5 | 4 | 4 | 4 |

## Failure observed
- The weak prompt was too broad and did not specify the intended audience.
- Responses could miss important details about the runway, throwing technique and fouls.
- The improved prompt sometimes produced less natural or less accurate responses.
- Some tools did not follow the requested format properly.

## Change made
- Added an experienced-athlete role and a school sports day context.
- Specified the four important topics.
- Added a word limit and simple-language requirement.
- Defined the expected format and tone.

## Result after change
- Responses became more focused on the sport and its basic process.
- The requested audience and structure were clearer.
- Some tools followed the instructions better, while others performed worse.

## Honest conclusion
The improved prompt provided more specific instructions, but it did not improve every tool's performance. ChatGPT and Gemini showed some weaknesses in following the requested format and tone. Copilot performed comparatively well after improvement. The results show that adding more instructions does not always guarantee a better response.

# **Prompt 02: 

**Task:** Get a simple explanation of how the stock market works for first-year college students.

## **Weak prompt (before)**

```
Explain how the stock market works.
```

## **Improved prompt (after)**

```
ROLE: You are a finance teacher with 10 years of experience teaching beginners.

TASK: Explain how the stock market works and how people buy and sell shares.

CONTEXT: You are teaching first-year college students who have no previous knowledge of finance or investing.

INSTRUCTIONS / CONSTRAINTS: Keep the explanation under 500 words. Explain difficult financial terms in simple language. Include a basic example of buying and selling shares. Do not recommend specific stocks or promise profits.

FORMAT / AUDIENCE / TONE: Start with a short introduction, followed by 5 bullet points explaining the main concepts and one simple real-life example. Beginner-friendly and educational tone.
```

## **Scores (1 to 5)**

| Tool    | Version | Relevance | Format | Tone | Accuracy |
| ------- | ------- | --------- | ------ | ---- | -------- |
| ChatGPT | Before  | 5         | 3      | 4    | 4        |
| ChatGPT | After   | 5         | 5      | 5    | 5        |
| Gemini  | Before  | 4         | 3      | 4    | 4        |
| Gemini  | After   | 5         | 4      | 4    | 4        |
| Claude  | Before  | 4         | 3      | 4    | 4        |
| Claude  | After   | 5         | 5      | 5    | 4        |
| Copilot | Before  | 4         | 4      | 3    | 4        |
| Copilot | After   | 5         | 4      | 4    | 4        |

## **Failure observed**
- The weak prompt produced a general explanation.
- Some important terms like shares, stock exchanges and dividends were not explained clearly.
- The answer could be too technical for beginners.
- No practical example was guaranteed.

## **Change made**
- Assigned the role of an experienced finance teacher.
- Specified first-year students as the target audience.
- Requested simple explanations of financial terms.
- Added a practical example and a word limit.

## **Result after change**
- Responses became easier for beginners to understand.
- Important stock market concepts were covered.
- Practical examples helped explain buying and selling shares.
- The answers followed a clearer structure.

## **Honest conclusion**
The improved prompt produced more beginner-friendly and organized explanations. It helped reduce unnecessary technical language. However, the weak prompt could still provide a correct basic explanation. The main improvement was clarity and relevance to the target audience.

# Prompt 03:

**Task:** Generate a Java program to check whether a given number is prime.

## **Weak prompt (before)**

```
Write a Java program to check prime number.
```

## **Improved prompt (after)**

```
ROLE: You are an experienced Java programming instructor.

TASK: Write a Java program to check whether a given number is prime or not.

CONTEXT: The program is intended for first-year computer science students who are learning basic Java programming.

INSTRUCTIONS / CONSTRAINTS: Use basic Java concepts only. Handle numbers less than 2 correctly. Avoid unnecessary advanced functions. Ensure that the code compiles without errors. Explain the logic step by step.

FORMAT / AUDIENCE / TONE: Provide the complete Java code first, followed by a sample input, sample output, and a short explanation. Use simple beginner-friendly language.
```

## **Scores (1 to 5)**

| Tool    | Version | Relevance | Format | Tone | Accuracy |
| ------- | ------- | --------- | ------ | ---- | -------- |
| ChatGPT | Before  | 5         | 3      | 4    | 4        |
| ChatGPT | After   | 5         | 5      | 5    | 5        |
| Gemini  | Before  | 4         | 3      | 3    | 4        |
| Gemini  | After   | 5         | 4      | 4    | 5        |
| Claude  | Before  | 4         | 3      | 4    | 4        |
| Claude  | After   | 5         | 5      | 5    | 5        |
| Copilot | Before  | 5         | 4      | 4    | 5        |
| Copilot | After   | 5         | 5      | 4    | 5        |

## **Failure observed**
- The weak prompt sometimes generated code without explaining the logic.
- Edge cases such as 0, 1 and negative numbers could be overlooked.
- Beginners might find the code difficult to understand.
- Sample input and output were not always included.

## **Change made**
- Specified the Java programming language and beginner level.
- Added instructions to handle edge cases.
- Requested complete code and sample output.
- Asked for a step-by-step explanation.

## **Result after change**
- Responses included more complete Java programs.
- Edge cases were handled more clearly.
- Sample inputs and outputs made testing easier.
- The explanations were more suitable for beginners.

## **Honest conclusion**
The improved prompt produced more complete and understandable coding solutions. It reduced the chances of missing important requirements. However, the generated code still needs to be compiled and tested before use. The improvement was mainly in completeness and explanation.

# **Prompt 04: **

**Task:** Summarize a long article into short and understandable points.

## **Weak prompt (before)**

```
Summarize this article.
```

## **Improved prompt (after)**

```
ROLE: You are a professional content summarizer.

TASK: Summarize the given article by identifying its main ideas and important information.

CONTEXT: The summary is intended for college students who need to understand lengthy articles quickly for academic purposes.

INSTRUCTIONS / CONSTRAINTS: Keep the summary between 150 and 200 words. Include only important information. Do not add facts that are not present in the original article. Avoid repetition and unnecessary explanations.

FORMAT / AUDIENCE / TONE: Provide a short introduction followed by 5 to 7 bullet points and a one-sentence conclusion. Use simple, clear and formal English.
```

## **Scores (1 to 5)**

| Tool    | Version | Relevance | Format | Tone | Accuracy |
| ------- | ------- | --------- | ------ | ---- | -------- |
| ChatGPT | Before  | 5         | 3      | 4    | 4        |
| ChatGPT | After   | 5         | 5      | 5    | 5        |
| Gemini  | Before  | 4         | 3      | 4    | 4        |
| Gemini  | After   | 5         | 5      | 4    | 4        |
| Claude  | Before  | 5         | 4      | 4    | 5        |
| Claude  | After   | 5         | 5      | 5    | 5        |
| Copilot | Before  | 4         | 3      | 3    | 4        |
| Copilot | After   | 5         | 4      | 4    | 4        |

## **Failure observed**
- The weak prompt sometimes generated lengthy summaries.
- Important points could get mixed with unnecessary details.
- The summary did not always follow a consistent structure.
- Some responses included repeated information.

## **Change made**
- Specified the expected word count.
- Requested 5 to 7 bullet points.
- Added instructions to include only key information.
- Restricted the AI from adding unsupported facts.

## **Result after change**
- Summaries became shorter and more organized.
- Important ideas were easier to identify.
- Repetition was reduced.
- The output became more useful for academic revision.

## **Honest conclusion**
The improved prompt gave better control over summary length and structure. Most tools followed the requested format more closely. However, a shorter summary does not always mean a more accurate summary, so important facts should still be checked against the original article.

# **Prompt 05: **

**Task:** Generate an interesting short story about friendship for school students.

## **Weak prompt (before)**

```
Write a story about friendship.
```

## **Improved prompt (after)**

```
ROLE: You are a creative story writer with experience writing stories for young students.

TASK: Write an interesting short story about friendship.

CONTEXT: The story is intended for school students who enjoy simple, relatable and meaningful stories.

INSTRUCTIONS / CONSTRAINTS: Write approximately 250 words. Include two main characters who face a difficult situation and help each other overcome it. Use simple vocabulary. Avoid complicated descriptions and unnecessary characters.

FORMAT / AUDIENCE / TONE: Give the story a suitable title. Write it in 3 to 4 short paragraphs and end with a meaningful moral. Keep the tone emotional, positive and engaging.
```

## **Scores (1 to 5)**

| Tool    | Version | Relevance | Format | Tone | Accuracy |
| ------- | ------- | --------- | ------ | ---- | -------- |
| ChatGPT | Before  | 5         | 3      | 4    | 5        |
| ChatGPT | After   | 5         | 5      | 5    | 5        |
| Gemini  | Before  | 4         | 3      | 4    | 4        |
| Gemini  | After   | 5         | 5      | 5    | 5        |
| Claude  | Before  | 5         | 4      | 5    | 5        |
| Claude  | After   | 5         | 5      | 5    | 5        |
| Copilot | Before  | 4         | 3      | 4    | 4        |
| Copilot | After   | 5         | 4      | 4    | 5        |

## **Failure observed**
- The weak prompt generated stories with unpredictable length.
- The storyline sometimes lacked a clear beginning, middle and ending.
- The moral message was not always included.
- The story could contain complicated vocabulary.

## **Change made**
- Specified the target audience and approximate word count.
- Added two main characters and a problem-solving situation.
- Requested a clear paragraph structure.
- Included a requirement for a meaningful moral.

## **Result after change**
- Stories followed a clearer structure.
- The characters and situations were more relatable.
- The moral message was easier to identify.
- The output became more suitable for school students.

## **Honest conclusion**
The improved prompt produced more structured stories and followed the requested requirements more consistently. However, creativity is subjective, and the weak prompt could sometimes generate a more interesting or original story. The improvement was mainly in controlling the storyline, length and format.
