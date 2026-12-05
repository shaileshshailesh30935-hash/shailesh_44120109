
import json
import os
import streamlit as st
from groq import Groq

# Initialize Groq API
api_key = os.getenv("GROQ_API_KEY") or st.secrets.get("GROQ_API_KEY", "")
c = Groq(api_key=api_key)

st.title("AI Invoice and Email Data Extraction")

# User input
t = st.text_area("Paste a messy invoice/email")

# AI prompt
p = (
    "Return ONLY valid JSON, no markdown, no code fences, no explanation. "
    "Extract key fields such as vendor, date, total_amount, currency, and line_items."
)

if st.button("Extract") and t:

    j = None
    content = ""
    last_try = 0

    # Retry mechanism
    for n in range(1, 4):
        last_try = n

        try:
            r = c.chat.completions.create(
                model="openai/gpt-oss-120b",
                messages=[
                    {
                        "role": "user",
                        "content": f"{p}\n\n{t}"
                    }
                ]
            )

            content = (r.choices[0].message.content or "").strip()

            # Validate JSON
            try:
                j = json.loads(content)
                break
            except ValueError:
                j = None

        except Exception as e:
            content = str(e)

    # Display result
    if j is not None:
        st.success("Extraction successful!")
        st.json(j)
    else:
        st.error(f"Failed after {last_try} tries: {content}")

    # Save result to file
    with open("day3.md", "a", encoding="utf-8") as f:
        f.write(
            f"\n\n## Invoice Extraction\n"
            f"- Valid: {bool(j is not None)}\n"
            f"- Tries: {last_try}\n"
            f"### Extracted Data:\n"
            f"```json\n{json.dumps(j, indent=4) if j else content}\n```\n"
        )
# 2-ai-coding
Add your files here. Delete this note when you add your first file.
