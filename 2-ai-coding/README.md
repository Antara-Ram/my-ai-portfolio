# Invoice / Email Data Extractor

## Project Overview

This is a small Streamlit web app that reads a messy invoice or email and pulls out the key details as structured JSON. The user pastes raw text into a text box, clicks **Extract**, and receives a JSON object with four fields: `name`, `date`, `amount`, and `category`.

## Problem Statement

Invoices and business emails are often unstructured. Important details such as the client name, billing period, amount, and type of work are buried in long paragraphs, signatures, and boilerplate text. Reading and copying these details by hand is slow and error-prone. This app automates that step so the data can be stored in a spreadsheet, database, or accounting tool.

## Technologies Used

- **Python** for the application logic
- **Streamlit** for the web interface (text area, Extract button, JSON viewer)
- **Language model based extraction** to convert free text into the target fields (the exact model and API are not visible in the screenshot and should be filled in by the developer)

## Features

- Paste any messy invoice or email text into a single input box
- One-click extraction through the **Extract** button
- Structured JSON output with four fields: `name`, `date`, `amount`, `category`
- Collapsible JSON viewer for easy reading
- Copy option on the output for quick reuse

## How It Works

1. The user pastes invoice or email text into the text area.
2. On clicking **Extract**, the app sends the text to the extraction logic.
3. The extraction logic asks for the four fields in a fixed JSON format.
4. The app parses the response and displays it in the JSON viewer.

## Sample Input

```text
Hi Ananya,

Thank you for trusting PixelCraft Studios with your Website UI/UX Redesign project. We truly appreciate the opportunity to work with you.

We have attached your invoice for the services completed between November 1 and November 30, 2026.

**Invoice Summary:**
- Invoice ID: INV-2026-084
- Total Payable: ₹45,000
- Last Date for Payment: December 18, 2026

For your convenience, payment can be made through NEFT/IMPS, UPI (pixelcraft@okaxis), or [our payment portal](https://example.com).

We look forward to working with you again!

Best wishes,  
Team PixelCraft Studios
```

**Output shown in the app:**

```json
{
  "name": "Ananya",
  "date": "November 1-30, 2026",
  "amount": "₹45,000",
  "category": "Website UI/UX Redesign"
}
```

## Testing and Results

| # | Test case | Input | Field | Expected | Extracted | Status |
|---|-----------|-------|-------|----------|-----------|--------|
| 1 | Output structure | Sample invoice/email | JSON format | Valid JSON with 4 keys | Valid JSON with 4 keys | Pass |
| 2 | Name extraction | Sample invoice/email | `name` | Client name from the text | "Ananya" | Unverified: not in visible input |
| 3 | Date extraction | Sample invoice/email | `date` | Billing period from the text | "November 1-30, 2026" | Unverified: not in visible input |
| 4 | Amount extraction | Sample invoice/email | `amount` | Amount with currency symbol | "₹45,000" | Unverified: not in visible input |
| 5 | Category extraction | Sample invoice/email | `category` | Type of work from the text | "Website UI/UX Redesign" | Unverified: not in visible input |

**Note:** The visible input box shows only a sign-off ("Thank you for your continued support. Best regards, PixelCraft Studios"). The name, date, amount, and category do not appear in that visible portion. Either the full text was longer and scrolled out of view, or the model returned values that are not in the source. Tests 2 to 5 must be rerun with the full input to confirm.

## Bug Identified

**Possible hallucinated extraction.** The app returns values (`"Ananya"`, `"November 1-30, 2026"`, `"₹45,000"`, `"Website UI/UX Redesign"`) that cannot be confirmed from the visible input. The sender is "PixelCraft Studios", yet the `name` field shows a personal name. This could mean:

- The model invented values that were not in the text, or
- The model picked the wrong entity (for example, a contact person) or pulled text from outside the input.

## Suggested Fixes

1. **Show the full input** so the source text can be checked against the output.
2. **Ground every field in the source.** Instruct the model to return `null` when a field is not present, and never to guess.
3. **Validate the output.** Use a schema (for example, Pydantic) to check types and formats. Verify that each extracted value appears in the input text, and flag any value that does not.
4. **Separate vendor and client.** Add explicit fields such as `vendor` and `client`, so "PixelCraft Studios" and a personal name are not confused.
5. **Lower randomness.** Set the model temperature to 0 for more consistent extraction.
6. **Normalize formats.** Standardize currency (for example, `45000` plus `currency: "INR"`) and dates (ISO format) to make downstream use reliable.
7. **Add tests.** Build a set of labeled sample invoices with expected outputs and run them on every change.

## Responsible AI Considerations

- **Privacy:** Invoices and emails contain personal and financial data. Avoid storing inputs or outputs unless needed, and do not send sensitive data to third-party services without consent and proper agreements.
- **Accuracy and hallucination:** Extracted financial values can cause real errors in billing or accounting. Treat output as a draft and require human review before use.
- **Transparency:** Show users the source text next to the extracted fields so they can verify the result.
- **Fairness:** Test with varied names, currencies, date formats, and languages so the tool works for all users, not only common formats.
- **Misuse:** Do not use the tool to process documents without the owner's permission.

## Conclusion

The app provides a simple, quick way to turn messy invoice and email text into structured data. The first test raised a real concern: some extracted values cannot be traced to the visible input. Before relying on the tool, the team should show the full source text, ground each field in the input, validate outputs, and rerun the test cases with complete data.
