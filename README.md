# Dukaan Mitra

Voice-first daily sales summary and reorder assistant for Indian kirana stores.
It runs fully in `MOCK_MODE` with browser speech recognition/TTS and can be
connected to Gnani Prisma, Timbre, and Evon through the three isolated adapter
modules.

## Architecture

```text
Browser mic/text ── WebSocket /ws/voice ──> FastAPI ──> intent parser
       │                                     │             │
       └── browser TTS <── response <───────┘       SQLite sales/stock
                                                        │
                                      rule analytics ───┴── reorder draft
                                                        │
                                     APScheduler ── mock Exotel/Twilio
```

## Run locally

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
Copy-Item .env.example .env
python -m backend.seed_data
uvicorn backend.main:app --reload
```

Open http://localhost:8000. The demo is keyless by default. Try:
`do kilo atta aur teen Maggi bika aaj`, `Maggi kitna bacha?`, `repeat`, or
`order mat karo`. CSV imports use columns `item,qty,price,date,unit,stock,type,customer`.

## 60-second demo

1. Show today's exact sales, comparison, and low-stock cards.
2. Tap the mic and say: “do kilo atta aur teen Maggi bika aaj”.
3. Ask: “Maggi kitna bacha?” and show the spoken answer plus live transcript.
4. Click **Approve WhatsApp order** and show the mocked supplier payload.
5. Explain the 9 PM scheduler and one retry/text fallback integration seam.

## Tests

```powershell
pytest
```

The rule engine is deliberately deterministic: the model adapters only extract
or phrase data; all totals, percentages, stock days, and pack rounding happen
in Python. `MOCK_MODE=false` requires the three Gnani URLs and API key in `.env`.

## Assumptions and limitations

- Gnani API schemas and Exotel/Twilio credentials are provider-specific; adapters
  use a small JSON/HTTP contract and are intentionally safe stubs.
- Browser speech recognition availability varies on low-end Android; text input
  remains available and browser TTS is the mock fallback.
- Seed data uses representative products and deterministic festival/weekend
  spikes, not a real shop's demand model.
- Audio resampling/VAD and telephony media streaming belong in the provider
  webhook implementation; the WebSocket contract is ready for that adapter.
- Credit sales are recorded as pending sales; repayment workflows are not modeled.
