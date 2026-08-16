# Kapture Finance — Collections Voicebot ("Maya")

AI Delivery Intern take-home assignment: a state-enforced outbound collections voice agent built on [Vapi](https://vapi.ai).

## What's in this folder

```
kapture-collections-voicebot/
├── README.md                    # This file
├── docs/
│   ├── HLD_Document.docx        # Full high-level design document
│   └── System_Architecture.png  # Pipeline diagram
├── vapi/
│   ├── system_prompt.txt        # The exact system prompt used in the Vapi assistant
│   └── tool_definitions.json    # Tool/function JSON schemas registered in Vapi
├── mock-server/
│   ├── server.js                # Express webhook that answers Vapi tool calls
│   ├── package.json
│   └── .env.example
└── tests/
    └── test_cases.json          # Manual test matrix used to validate the flow
```

## Setup (how to run this yourself)

1. **Install dependencies**
   ```bash
   cd mock-server
   npm install
   ```
2. **Run the mock server**
   ```bash
   npm start
   # Kapture Mock Collections Webhook Server running on port 3000
   ```
3. **Expose it publicly** (Vapi needs an HTTPS URL it can reach)
   ```bash
   ngrok http 3000
   ```
   Copy the `https://xxxx.ngrok-free.app` URL it gives you.
4. **Create the Vapi assistant**
   - Transcriber: Deepgram `nova-2`
   - Model: GPT-4o (or GPT-4o-mini), temperature `0.1`
   - Voice: ElevenLabs / Cartesia, a calm professional voice
   - Paste `vapi/system_prompt.txt` as the system prompt
   - First message: *"Hello, this is Maya calling from Kapture Finance. Am I speaking with Mr. Rahul Sharma?"*
5. **Register the tools** — paste each object from `vapi/tool_definitions.json` into the assistant's Tools tab, replacing `YOUR-NGROK-URL` with your real ngrok URL.
6. **Test call** — use Vapi's web call widget or a phone number, and run through the scenarios in `tests/test_cases.json`.

## Design choices

- **GPT-4o at temperature 0.1** — collections calls need consistent, literal adherence to the disclosure/verification rules; low temperature reduces the chance of the model improvising past a compliance gate.
- **Deepgram Nova-2** — good accuracy on telephony-quality (8kHz) audio and low latency, important for the <1.2s round-trip budget.
- **State machine encoded as explicit STATE 0–4 blocks in the prompt, gated by tool results** — rather than trusting the model's own sense of "have I verified this person," the prompt is written so debt disclosure literally cannot be reached in the text before a `verify_customer` tool call with `verified: true` has occurred. This is the single most important design decision in the whole build: auth has to be state-enforced, not prompt-discretionary.
- **Mock webhook server** — returns deterministic responses (verification succeeds only for codes `1234` or `1995`) so the same test script produces reproducible transcripts for grading/demo purposes.

## What broke and how I debugged it

- Early versions of the prompt sometimes let the model "confirm" identity purely from conversational tone (e.g., "sure, sounds right") without actually calling `verify_customer`. Fixed by adding the explicit rule *"DO NOT proceed until tool response is received"* and testing with TC-001, which specifically tries to extract the amount before verification.
- The mock server initially returned a bare JSON object instead of the `{ results: [{ toolCallId, result }] }` envelope Vapi expects for tool responses — Vapi silently ignored the tool result until this was fixed.
- Needed to add a one-retry rule for failed verification; without it, the bot would either loop forever or give up on the very first wrong digit, which is too strict for real callers who mishear the question.

## What I'd improve with more time

- A code-level guard (regex/keyword filter) on top of the prompt rule that blocks debt-related tokens from ever being spoken before the AUTHENTICATED state, as defense-in-depth beyond prompt instructions alone.
- An automated eval harness that runs `tests/test_cases.json` against real call transcripts and scores pass/fail, instead of manual listening.
- Real SMS/WhatsApp payment-link delivery via Twilio or a similar provider instead of a mocked `send_payment_link`.
- A/B testing different opening lines and negotiation phrasing against PTP rate, and load-testing the webhook for concurrent calls.

## Demo

- Call recording: *[add your Loom / Vapi call link here]*
- Scenarios shown: (1) successful Promise-to-Pay, (2) one edge case (dispute / wrong-person / already-paid)
