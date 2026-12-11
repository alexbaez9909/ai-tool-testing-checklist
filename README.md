# AI Tool Testing Checklist

**A plain-language checklist for checking that something an AI built for you actually works, written for people who don't code.**

If an AI agent built you a tool (a spreadsheet checker, an email filter, a booking helper, a small app), how do you know it's right? Asking the same AI "does it work?" isn't enough. It will usually say yes.

This checklist is the process I use as a business owner without a software engineering background. The idea is simple: **the tool gets tested by someone (or some AI) that never saw how it was built, on examples the builder never saw.** You, the owner, make the final call.

## Who it's for
- Business owners and solo founders who have AI build tools for them
- Anyone running AI agents on real work (email, scheduling, data cleanup)
- Builders who want a simple, repeatable "is this ready?" check

No coding is needed to use it. You need two separate AI chats or agents (one builds, one tests) and about an hour.

## What's inside
| File | What it is |
|---|---|
| [CHECKLIST.md](CHECKLIST.md) | The checklist: 7 stages, each with plain yes/no checks |
| [example/](example/) | A made-up worked example: testing an AI-built "appointment reminder checker" |
| [LICENSE](LICENSE) | CC BY 4.0: free to use, share and adapt with credit. Chosen because this is a document, not software; CC BY is the standard license for reusable writing, while MIT is meant for code. |

## The 7 stages at a glance
1. **Write the rules first:** what the tool must and must never do.
2. **Separate the builder and the tester:** different chats or agents that don't share notes.
3. **The tester writes and seals the test cases:** before the tool is finished.
4. **Freeze the tool:** no more changes during the test.
5. **Run the test twice:** the same result both times, or it doesn't count.
6. **Report misses by type, never the answers:** so the builder fixes the cause, not the example.
7. **You decide:** the tester never approves its own results.

## Why I made this
I'm an entrepreneur, not a software engineer. I've had AI build tools that looked perfect and still failed tests they hadn't seen. One missed just a couple of its most important cases, so it went back for a fix. Another kept failing round after round, and I stopped it. That's the point: the test caught problems before customers did.

## What this is not
- Not a replacement for a professional security review or legal compliance check.
- Not a guarantee. A tool that passes is "passed these tests", not "perfect".
- Not tied to one AI company. It works with any AI tools.

## Contributing
Suggestions in plain language are welcome. Please keep examples made-up: no real customer data.

Made by Alex Baez. Portfolio: [alexbaez.pages.dev](https://alexbaez.pages.dev) · X: [@xrpmexi](https://x.com/xrpmexi)
