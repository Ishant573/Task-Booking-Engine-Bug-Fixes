# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar's Saturday page stopped at 10 pm and did not offer the advertised 11 pm slot. | `src/slots.js`, `openHours`: it always used the venue's regular closing time and ignored its Friday/Saturday `lateClose`. | Use the late closing time when the slot date falls on a configured late-close day. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | A Thursday 5 pm box-cricket slot was priced at Rs 800 instead of Rs 1,400. | `src/pricing.js`, `priceFor`: peak pricing started only after 17:00, leaving the 17:00 slot off-peak. | Start peak pricing at 17:00 (`hour >= 17`). | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C3 | The page displayed a price such as Rs 80,000 rather than Rs 800, because paise were shown as whole rupees. | `public/format.js`, `formatRupees`: it formatted the paise integer directly without dividing by 100. | Convert paise to rupees and show any remaining paise as two decimal digits. | `test/format.test.js`: "paise are shown as rupees" |
| 4 | C5 | The valid `+91 98xxx xxxxx` phone format was rejected. | `src/phone.js`, `normalisePhone`: it removed spaces only and validated the entire string as 10 digits. | Strip spaces and hyphens, remove the permitted Indian dialing prefix, then validate and store the remaining 10 digits. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## The migration I added

File name, what it creates, and why a check in JavaScript alone could not stop double bookings.

## Replay results

- Self-check day 2026-11-28: paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.
- Proof day 2026-12-05: paste the `fingerprint` line.

## One thing I learned

Two or three sentences.
