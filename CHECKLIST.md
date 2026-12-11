# The AI Tool Testing Checklist

Use this before you let an AI-built tool touch real customers, money or messages. Tick every box. If a box can't be ticked, the tool isn't ready.

**Roles (keep them separate):**
- **Builder:** the AI chat or agent that makes the tool.
- **Tester:** a *different* AI chat or agent (or a person) that checks it. It never sees the builder's work notes.
- **Owner:** you. Only you decide if the tool goes live.

---

## Stage 1: Write the rules first
- [ ] I wrote down, in plain sentences, what the tool must do. Example: "Flag any reminder sent to a customer who cancelled."
- [ ] I wrote down what it must **never** do. Example: "Never send to the same person twice in one day."
- [ ] I marked which rules are **critical** (a mistake hurts a customer, costs money or breaks trust) and which are **general** (nice to get right).
- [ ] I described what the tool takes in and what it puts out, with one made-up example of each.
- [ ] The rules are saved in one file both the builder and tester can read.

## Stage 2: Separate the builder and the tester
- [ ] The tester is a different chat, agent or person from the builder.
- [ ] The tester can read **only** the rules and use the finished tool. It can't see the builder's notes, drafts or conversations.
- [ ] The tester has no access to real customer data. It uses made-up examples only.
- [ ] The builder agrees not to look at the tester's test cases.

## Stage 3: The tester writes and seals the test cases
- [ ] The tester writes test cases from the rules alone, before the tool is finished.
- [ ] There are cases for every critical rule, including tricky edge cases (blank fields, odd spelling, duplicates, dates at the edge).
- [ ] Each case has the expected answer written down.
- [ ] The tester "seals" the cases: saves them where the builder can't read them, and records a fingerprint (for example a file checksum, or simply a dated copy you keep) so nobody can quietly change them later.

## Stage 4: Freeze the tool
- [ ] The builder says "done" and stops changing the tool.
- [ ] I saved the exact version being tested (a dated copy, or a version number).
- [ ] The tester confirms it is testing that exact version.

## Stage 5: Run the test twice
- [ ] The tester runs every sealed case against the frozen tool.
- [ ] The tester runs them all a **second time**.
- [ ] Both runs give the same results. If not, the tool is unpredictable. Stop and fix that first.

## Stage 6: Score it and report misses by type
- [ ] I set the pass bar **before** seeing results. Mine: **100% of critical cases** and **at least 95% of general cases**.
- [ ] The tester reports scores (for example "critical 15 of 16, general 23 of 24") and lists misses by **type** ("missed duplicate names with different capital letters"), **not** by showing the test cases or answers.
- [ ] If a test case itself was wrong, the tester says so openly and removes it from the score ("1 case voided: expected answer was wrong").
- [ ] The builder fixes the **cause** of each miss type, not the individual example.
- [ ] The builder gets **one** rerun on the same cases. After that, the tester writes a **fresh** set the fixed tool has never seen. Final approval always uses unseen cases.

## Stage 7: The owner decides
- [ ] The tester never approves its own results. It only reports.
- [ ] I read the scores and the miss types and decide: go live, fix again, or stop.
- [ ] If it keeps failing, I'm allowed to stop. Not every tool is worth finishing.
- [ ] When it goes live, I keep the test cases so I can re-run them after any future change.

---

## Quick red flags
- The builder also wrote the tests. ❌
- "It passed" but nobody can say which version passed. ❌
- The score changes when you run it again. ❌
- The fix only works for the exact example that failed. ❌
- The AI says "approved" and nobody human checked. ❌

## Prompts you can copy (plain language)
**To the tester (start):**
"You are an independent tester. Here are the rules for a tool. Without seeing how it was built, write [N] test cases with expected answers, including tricky edge cases for every rule marked critical. Don't share these cases with anyone. Give each case an ID."

**To the tester (report):**
"Run all cases twice on version [X]. Report: critical score, general score, whether the two runs matched, and the types of misses. Do not reveal the cases or the expected answers."

**To the builder (fix):**
"The tester found these miss types: [list]. Fix the underlying cause for each type. Don't ask for the test cases."
