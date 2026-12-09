# OPD Help-Desk Chatbot (built with prompts, not code)
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School
| Day 1
**Author:** Yuktika Sood
## What it does
A chatbot for the fictional Sunrise Multispeciality Hospital. It answers OPD
timings, fees and insurance questions in English, Hindi or Punjabi, refuses
medical advice, and sends emergencies to 108.
## How I built it
1. Wrote a system prompt with knowledge, format and guardrail rules.
2. Ran it in Google Colab with the Gemini API and a Gradio chat window (Prompt
Studio).
3. Changed the prompt and watched the bot change; A/B tested a weak vs a strong
prompt.
4. Sent my session to NotebookLM and asked which prompts worked best.
## My system prompt
> You are a patient-relations executive. Summarise the complaint below in exactly 3 bullet points, then give 1 root cause and 1 action. Do not add facts that are not in the text.

Complaint: I came for my mother's cardiology follow-up at 10 am. We were told to wait, then sent to billing twice because the TPA approval was not updated. Nobody explained anything. We finally saw the doctor at 1:15 pm and she was kind, but my mother is diabetic and missed her lunch. Very poor coordination.
## Screenshots
![Hindi answer]<img width="1117" height="703" alt="day1-chatbot-hindi-answer" src="https://github.com/user-attachments/assets/b3199939-17c7-4019-b075-0286a233eddc" />


## Files
- `Day1_Your_First_Hospital_Chatbot.ipynb` - the notebook (open it in Colab)
- `prompt_log_day1.csv` - every prompt I tried
- `notebooklm_source_pack_day1.md` - the pack I uploaded to NotebookLM
- `Day1_Lab_Report.docx` - lab report
## Skills shown
System prompts | Guardrails | Multilingual chatbot | Gradio | Gemini API |
NotebookLM | CLO01-CLO03
## AI use
Answers come from Google Gemini. The hospital is fictional; no real patient data
was used. Testing and conclusions are my own.
