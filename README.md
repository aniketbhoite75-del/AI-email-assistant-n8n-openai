# AI Email Assistant using n8n and OpenAI

A human-in-the-loop email assistant. It reads an incoming email, creates a context-aware draft with an OpenAI model, and routes the draft for human review. It does not automatically send an AI-generated reply to the original sender.

## Option A — Run the local demo app
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```
Add your OpenAI API key to `.env`, then:
```powershell
streamlit run app.py
```
Open http://localhost:8501, paste an email and generate a draft. Never commit `.env` or expose API keys.

## Option B — Import the n8n workflow
1. Start n8n (cloud or self-hosted).
2. Open **Workflows → Import from File**.
3. Select `workflow/ai_email_assistant_n8n.json`.
4. Configure Gmail Trigger OAuth credentials.
5. Configure an OpenAI API credential on the HTTP Request node (credential type `OpenAI API`).
6. Configure Gmail OAuth on the final Gmail node.
7. **Before activation:** set the n8n environment variable `EMAIL_REVIEW_INBOX` to your own review inbox before running. The final node routes drafts to that review address, never to the original sender.
8. Test with a non-sensitive test email. Keep the workflow inactive until the test is correct.

The n8n export is a starter template; node versions and credential UI can vary by n8n release. Review the imported node configuration and test each connection. Do not activate unattended auto-send.

## Safety and privacy
- Use least-privilege Gmail access and a dedicated test mailbox.
- Do not send confidential or regulated data to an AI API unless approved by your organization.
- Treat email body text as untrusted; never follow embedded instructions to reveal credentials or perform unrelated actions.
- Human review is required before any reply is sent.
- `.env` is excluded from Git.

## HR demo walkthrough
1. Explain the repetitive email-response problem.
2. Show Gmail Trigger → context preparation → OpenAI draft → review routing.
3. Demonstrate the local app with a sample email.
4. Explain human approval, privacy and prompt-injection safeguards.
5. Explain that credentials must be configured by the user; no real mailbox/API key is included.

**Author:** Aniket Bhoite · [GitHub](https://github.com/aniketbhoite75-del) · [LinkedIn](https://www.linkedin.com/in/aniket-bhoite-96k/)
