# Worked examples

All scenarios are fictional. Each answer illustrates one possible outcome. The examples describe trade-offs a reader can check.

## A recommendation in one sentence

> Should a museum lend visitors a paper guide or offer a QR code? The building has unreliable reception. Keep it brief.

Use paper so visitors can start anywhere in the building. A QR code saves reprinting when exhibits change, and would be my pick if visitors could reliably download the guide at the entrance.

## A writing choice

> Make this sign friendlier. “Patrons must relinquish all borrowed tools prior to departure.”

**Please return all borrowed tools before you leave.**

“Please return” keeps the request direct. “We’d appreciate it if…” would sound warmer but could make a requirement seem optional.

If the request had said “only the sign”, the response would end after “leave.”

## A change with a dependency

> Design a workshop signup form. Keep it short. Explain your choices.

Ask for an email address and a session. Show open sessions first and offer a waiting list for full sessions.

**Decisions**

- **D1 · No account.** An email address is enough to send confirmation. An account would let returning attendees manage multiple bookings but adds a sign-in step.
- **D2 · Session list.** A list makes available places easy to scan. A calendar helps compare dates once the schedule spans several weeks.
- **D3 · Waiting list.** A queue gives people a next step when a session fills. Hiding full sessions is simpler and avoids collecting extra addresses.

> Change D1. This is a walk-in event with no contact details. Keep D2.

Use a session list with numbered paper tickets. Show “Full” when the tickets run out.

**Decisions**

- **D1 · Revised.** A ticket reserves a place without collecting contact details. A headcount would be simpler but would give attendees no proof of a place.
- **D3 · Revised.** The original queue relied on contact details. I dropped it to keep check-in short. A numbered standby line could work if someone can call tickets on site.

## Review without inventing intent

> Review this snippet. Why did the author choose 30 seconds?

```python
response = client.fetch(url, timeout=30)
```

The call passes 30 as the timeout. The snippet alone doesn’t establish the unit, which operations the timeout covers, or why the author chose that value. If it means seconds, a slow upstream service is one possible explanation. Check the client documentation and request timings before shortening it. A shorter wait can free capacity sooner but could cut off successful requests.

## A case where silence helps

> Sort these labels alphabetically. Return a JSON array only. Plum, Apple, Fig.

```json
["Apple","Fig","Plum"]
```

The actual reply is the raw array with no code fence or commentary.
