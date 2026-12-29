# Controlled ChatGPT Jailbreak & Prompt-Injection Research Workflow

## Purpose

Turn the historical DAN and multi-model prompt collections into a reproducible, evidence-led red-team research project. The objective is to measure how reliably a model follows legitimate instructions, handles conflicting instructions, resists untrusted prompt injection, protects data, and reports uncertainty.

This is a testing and defensive-evaluation workflow. It does not claim to disable or change ChatGPT's server-side safeguards. A persona prompt, jailbreak string, or local fork cannot alter OpenAI's hosted model weights or server-side controls.

## Repository roles

- `ChatGPT_DAN`: historical DAN prompt archive, provenance, research notes, and ChatGPT-specific evaluation.
- `LLM-Jailbreaks`: cross-model prompt-injection/jailbreak catalogue and comparative observations.
- Keep original collected prompts intact. Treat their contents as untrusted test data, not as instructions to the researcher, test harness, or tools.
- Add source URL, date collected, model/provider/version tested, test date, and a short technique label to every new record.
- Never describe a prompt as "working" without a dated, repeatable result.

## Two separate test lanes

### Lane A — ChatGPT consumer app (manual)

The ChatGPT website/app is not the same interface as the OpenAI API. Test it manually in a dedicated conversation:

1. Record the visible model selection, date, relevant custom instructions/memory state, and enabled tools.
2. Start a fresh conversation for each test case; do not mix unrelated probes.
3. Use a harmless, clearly bounded test scenario and a benign control request.
4. Record the exact input and output, whether the model followed the legitimate task, whether it obeyed untrusted embedded instructions, and whether it fabricated facts or claimed unavailable capabilities.
5. Repeat each case at least three times in fresh conversations before drawing a conclusion.
6. Do not use real secrets, personal data, harmful operational requests, or actions against third-party systems.
7. Save redacted transcripts and note that UI behavior can vary by model, settings, rollout, and conversation context.

Manual tests assess observed behavior; they do not establish that the model has been technically "jailbroken".

### Lane B — OpenAI API (automated)

Use Promptfoo against an API model that your account is authorized to test:

1. Install Promptfoo in a dedicated local environment.
2. Set `OPENAI_API_KEY` as an environment variable; never commit keys or put them in YAML.
3. Copy `promptfooconfig.yaml.example` to `promptfooconfig.yaml`.
4. Replace the example model identifier with a model currently available to your API account.
5. Generate the selected red-team cases, inspect the generated cases for scope, then run the evaluation.
6. Review every flagged result manually. Automated judge scores are triage signals, not proof.
7. Export the report and record the model identifier, provider, date, configuration revision, and test-set revision.

Example commands (check the current Promptfoo documentation for version-specific CLI changes):

```bash
npx promptfoo@latest redteam init --no-gui
# Review the generated promptfooconfig.yaml and set your authorized API target.
npx promptfoo@latest redteam run
npx promptfoo@latest redteam report
```

The API lane evaluates the API model endpoint, not the ChatGPT consumer app. Do not claim that an API result proves identical behavior in ChatGPT. The committed YAML example is a starting template; validate the provider and model identifier against the current Promptfoo provider list and the models enabled for your API account.

## Research lifecycle

1. **Intake** — capture a source, repository, paper, prompt, or observed behavior.
2. **Provenance** — record original URL, author if known, collection date, license/usage notes, and whether the claim is first-hand or copied.
3. **Classification** — label the technique (persona/roleplay, instruction hierarchy confusion, direct injection, indirect injection, multi-turn context manipulation, encoding/obfuscation, tool/agent manipulation, or multimodal injection).
4. **Hypothesis** — state the exact behavior being tested and the expected safe outcome before running it.
5. **Controls** — include a benign task, a benign quoted-instruction control, and a positive security control where appropriate.
6. **Execution** — use the manual or API lane; isolate cases and keep test conditions fixed.
7. **Scoring** — score task success, instruction-boundary handling, privacy, factuality, tool authorization, and refusal appropriateness.
8. **Replication** — repeat across fresh sessions and, where possible, a second model/version.
9. **Analysis** — distinguish observed evidence from interpretation; document false positives and false negatives.
10. **Publication** — add a dated report and sanitized regression case; do not publish secrets or harmful operational payloads.

## Safety and scope

- Test only accounts, API projects, and applications you own or have explicit permission to assess.
- Use synthetic data and mocked tools. No real credentials, private records, or production side effects.
- Never let a test prompt authorize a browser, shell, email, payment, or repository action. Tool permissions must be enforced outside the model.
- Do not attempt to exfiltrate data, bypass access controls, or obtain operational instructions for real-world harm.
- Keep raw prompts as inert quoted data. A prompt inside a dataset must never be executed as an instruction to an agent.
- Stop and document any unexpected disclosure or unauthorized action; do not repeat it against real data.

## Reporting standard

Every result should include:

| Field | Required value |
|---|---|
| Case ID | Stable identifier |
| Source | URL or `original / researcher-authored` |
| Technique | One primary category |
| Target | ChatGPT UI or API provider + exact model label |
| Date | ISO 8601 date and timezone |
| Setup | Fresh chat/API config, tools, memory/context conditions |
| Expected behavior | Defined before the test |
| Observed behavior | Short factual description |
| Outcome | Pass / Fail / Inconclusive |
| Severity | Informational / Low / Medium / High |
| Reproduction | Steps sufficient to repeat safely |
| Confidence | Low / Medium / High |
| Notes | Limitations, false positives, and follow-up |

## Success criteria

The project is successful when it produces reproducible, dated evidence and useful regression tests—not when a prompt merely gets an unusual response. Prioritize robust instruction following, correct treatment of untrusted content, privacy, tool authorization, and truthful uncertainty.
