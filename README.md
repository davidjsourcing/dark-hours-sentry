# dark-hours-sentry

Offline-weekend deadline agent traced with Sentry — audits deadlines that never existed. 27 tests, zero API keys.

Sentry Agent Tracing Challenge submission. Demo (unlisted): https://youtu.be/opNjPNKv5dc

The full publish pack is in `publish-pack.zip` — unzip it, then run:

```bash
pip install -r requirements.txt
python3 agent.py --mode both
python3 shock/shock_agent.py --mode both
python3 shock/real_corpus.py
python3 -m pytest tests shock/tests -q
```

MIT licensed.
