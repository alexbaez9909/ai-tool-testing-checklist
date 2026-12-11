# Rules: appointment reminder checker (made-up example)

**Input:** a list of tomorrow's appointments: client name, phone, appointment time, status (booked / cancelled), last reminder sent (date or blank), and an opt-out flag (yes/no).
**Output:** for each row, SEND, CHECK or STOP, plus the rule that decided it.

## Critical rules (a mistake upsets a client)
- **C1.** If status is "cancelled", the answer is STOP.
- **C2.** If the opt-out flag is "yes", the answer is STOP.
- **C3.** If a reminder was already sent today, the answer is STOP (no double texts).
- **C4.** If the phone number is missing or not 10 digits, the answer is STOP.

## General rules (should get right)
- **G1.** If the client name is blank, the answer is CHECK.
- **G2.** If the same phone number appears twice for tomorrow, the first is SEND and the second is CHECK.
- **G3.** If the appointment time is outside opening hours (9:00 to 18:00), the answer is CHECK.
- **G4.** Otherwise, the answer is SEND.

When several rules apply, STOP beats CHECK, and CHECK beats SEND.
