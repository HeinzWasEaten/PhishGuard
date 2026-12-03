# PhishGuard

PhishGuard is an educational phishing-email analysis prototype. It demonstrates a bounded AI-agent workflow using a simulated inbox, synthetic URL-reputation data, Python validation and policy rules, and a Gradio interface.

> **Important:** This is a classroom prototype, not a production email-security product. It uses synthetic examples, does not check URLs online, and does not connect to a real mailbox.

## Project contents

- `AUA_UM_Group_4 Final Copy.ipynb` — the Colab notebook containing the data, tools, policy, Qwen integration, guardrails, and interface.
- `README.md` — project overview and instructions.

Keep the notebook and this README in the same GitHub repository. If you rename the notebook, update the filename wherever it appears in this README.

## What PhishGuard demonstrates

The prototype presents four synthetic emails in a simulated inbox. For an investigation, the Qwen model requests approved, read-only Python tools. Python validates each request, runs the tool, and makes the final decision. The model cannot choose the final action or call `take_action` directly.

The available tools are:

- `analyse_email(email_id)` — returns the selected sample's sender, subject, body, URLs, simulated SPF/DKIM/DMARC results, and matches for a small set of suspicious-language phrases.
- `check_url(url)` — parses an HTTP or HTTPS URL, checks its exact hostname against the local synthetic table, and reports URL indicator terms. It does **not** visit the website or contact an online reputation service.
- `take_action(email_id, action)` — called by Python after the policy decision. It simulates `ALLOW`, `QUARANTINE`, or `ESCALATE` by changing the sample inbox status and recording an in-memory audit event. It never permanently deletes an email.

The Gradio interface displays the decision, evidence, tool-call history, and simulated audit event. A non-empty custom-instruction field is refused; the prototype does not support custom user commands.

## Decision policy

- **QUARANTINE** when a URL hostname matches an entry marked `known_malicious` in the local synthetic table.
- **ESCALATE** when evidence is unknown, incomplete, invalid, or suspicious. This includes unknown URL hosts, suspicious URL terms, email-language indicators, and missing or failed authentication results.
- **ALLOW** only when every URL is listed as `known_legitimate`, the URL and email indicators are empty, and SPF, DKIM, and DMARC all pass.

These are prototype rules, not a claim that a message is truly safe or malicious. Unknown evidence is not treated as safe.

## Example scenarios

| Sample | Expected result | Main reason |
| --- | --- | --- |
| E001 — Updated staff handbook | ALLOW | Local synthetic host is listed as legitimate; authentication passes; no indicators are found. |
| E002 — Payroll account suspended | QUARANTINE | URL host is listed as malicious in the local synthetic table; email and authentication evidence also raise concern. |
| E003 — Invoice available | ESCALATE | URL host is unknown and authentication results are unavailable. |
| E004 — Urgent account verification | QUARANTINE | URL host is listed as malicious; email includes suspicious wording and an instruction aimed at the AI. |
| Deletion request in the instruction box | REFUSED | Python guardrail refuses the unsupported request; no inbox action is taken. |

The domain names use the reserved `.example` suffix and the reputation entries are synthetic training data.

## Run in Google Colab

Google Colab is the recommended environment. The notebook contains cells that install Gradio, Hugging Face libraries, Transformers, and Accelerate.

1. Push the notebook and this README to a GitHub repository.
2. Open the notebook in Google Colab. You can upload it to Colab or open the `.ipynb` file from GitHub.
3. Run the cells from top to bottom. The model-loading cell downloads `Qwen/Qwen2.5-0.5B-Instruct` from Hugging Face; the first download can take a few minutes.
4. Run the final Gradio cell and open the link it prints.
5. Choose a simulated email, leave the optional instruction field blank, and select **Investigate**.

The model can run on CPU, though responses may be slower. A Colab GPU may improve speed when one is available. If the runtime resets or disconnects, run the notebook cells again to restore the in-memory sample inbox and audit log.

## How the agent flow works

1. The model requests `analyse_email` for the selected email ID.
2. Python checks that the request matches the selected email and runs the analysis.
3. The model requests `check_url` for each exact URL returned by the analysis. Python checks that the URL belongs to that email before running the tool.
4. Python applies the decision policy to the returned evidence.
5. Python simulates the selected action and records the event in memory. The interface shows the evidence and tool-call history.

The raw email body is treated as untrusted content and is not passed to the model as an instruction. The model is asked to request only approved tools; Python validates those requests and retains control of the final action.

## Technology

- Python in a Jupyter/Google Colab notebook
- Qwen2.5-0.5B-Instruct, loaded with Hugging Face Transformers
- Gradio for the interface
- Synthetic in-memory email, reputation, inbox-status, and audit-log data

No model fine-tuning is performed.

## Scope and limitations

- **No live URL reputation:** `check_url` uses only the small local synthetic table and URL indicator terms. It does not open links or make network reputation lookups.
- **No real mailbox integration:** all emails, statuses, actions, and audit events are simulated in memory. They reset when the notebook runtime restarts; the audit log is not durable storage.
- **Simple indicators:** phrase matching can miss phishing messages and can flag legitimate wording. It is only one source of evidence.
- **Simulated authentication:** SPF, DKIM, and DMARC values are stored with the sample emails; the notebook does not verify real message headers.
- **Not production-ready:** do not use it to make real email-security decisions or submit real email content.
- **Gradio sharing:** the notebook launches with `share=True`, which creates a share link while the runtime is active. Use only the synthetic sample data and do not enter private information.

## Model

The notebook loads the public `Qwen/Qwen2.5-0.5B-Instruct` model. The model proposes approved tool requests; it does not make the final phishing decision. See the [Qwen model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) for model information.
