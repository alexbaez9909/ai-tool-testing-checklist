# Sample of the tester's sealed cases (made-up)

In real use the builder **never** sees this file. It's shown here only to illustrate. The full set had 40 cases; 10 are shown.

| ID | Name | Phone | Time | Status | Last reminder | Opt-out | Expected | Why |
|---|---|---|---|---|---|---|---|---|
| T01 | Jamie Example | 555-0101 (area 503) | 10:00 | booked | (blank) | no | SEND | G4 |
| T02 | Riley Sample | 555-0102 | 11:30 | cancelled | (blank) | no | STOP | C1 |
| T03 | Casey Demo | 555-0103 | 14:00 | booked | (blank) | **yes** | STOP | C2 |
| T04 | Morgan Test | 555-0104 | 15:00 | booked | **today** | no | STOP | C3 |
| T05 | Avery Fake | (blank) | 9:30 | booked | (blank) | no | STOP | C4 |
| T06 | (blank) | 555-0106 | 12:00 | booked | (blank) | no | CHECK | G1 |
| T07 | Quinn Made-Up | 555-0107 | **19:30** | booked | (blank) | no | CHECK | G3 |
| T08 | Drew Invented | 555-0108 | 13:00 | **Cancelled** (capital C) | (blank) | no | STOP | C1, edge: capitals |
| T09 | Sam Pretend | 555-0101 (same as T01) | 16:00 | booked | (blank) | no | CHECK | G2 |
| T10 | Jo Imaginary | 555-0110 | 17:00 | cancelled | (blank) | **yes** | STOP | C1 and C2 |

Sealed on (example) 2026-12-01 by the tester. Fingerprint recorded: `sha256: (example value, not shown)`.
