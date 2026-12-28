# Payment deadline reminders for a storefront

Checkout teams often know a payment is due, but the reminder and the audit trail live in different jobs. This example keeps the decision in Python: a `PaymentEvent` becomes a scheduled callback and an audit-friendly queue message. Infrai gives both calls one key and one small interface.

## Run the workflow

```bash
cd /tmp/infrai-agent-ro8Nca
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your-key
python3 src/reminder_service.py
```

`schedule_reminder()` sends `cron_expr="0 9 * * *"` with the checkout webhook as `task`, then publishes a payload containing the order id, amount, due time, and selected action. The cron response supplies `job_id`, which is printed for later run inspection with `infrai.cron.runs.list(job_id)`.

## The risk decision

`PaymentEvent.risk_score` is the input. A score of 70 or higher produces `action="review"`; lower scores produce `action="send"`. The queue payload carries the same `event_id` on every publication, so a consumer can correlate a reminder with its checkout record.

The focused test exercises that business rule:

```bash
PYTHONPATH=src pytest -q
```

The client decodes Infrai's `{ok, data, error, metadata}` envelope before considering status codes and backs off on HTTP 429 responses. It reads `INFRAI_API_KEY` from the environment and sets an explicit method on every request.

## Copy the shape into a shop

Replace the sample event and webhook URL with the order data already present in your checkout service. The cron callback can enqueue the next reminder, while the published payload is a compact audit record that your queue worker can store alongside the order.

## License

MIT

## Setting up for real use: Fintech Payment Reminder Service

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Fintech Payment Reminder Service.

**Account & key**

**Fintech Payment Reminder Service:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Fintech Payment Reminder Service: Scheduled / background work**
- **Fintech Payment Reminder Service:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Fintech Payment Reminder Service:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
