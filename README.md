# TaughtOnce

**Which instructions should follow you into your next AI chat?**

[**Handoff**](https://github.com/TaughtOnce/handoff) turns labeled notes into a prompt you can read before sharing. The prototype runs locally in Python with fictional data and no API key.

[TaughtOnce website](https://taughtonce.xyz/) · [Client proposal](https://taughtonce.xyz/?template=proposal&audience=client#examples)

## One brief, two audiences

An agency quotes $8,000 for a redesign. The client needs the price. The team also needs its $6,500 delivery cost to check the margin.

[Compare the two prompts](https://github.com/TaughtOnce/handoff#one-brief-two-audiences) to see what changes when you switch readers. The cost stays in the team prompt because the author labeled it as an internal instruction. Anything in the shared task goes to both readers.

[Try the release notes and support examples](https://github.com/TaughtOnce/handoff#try-another-audience). In the support example, both readers see the same delay. Only the engineer’s prompt includes the internal job ID.

## Inside the experiments

| Question | What we observed |
| --- | --- |
| [Does the budget travel?](https://github.com/TaughtOnce/handoff#change-the-project) | The design review gets four instructions. Switching back to the pilot restores its budget as a fifth. |
| [Does an example become a preference?](https://github.com/TaughtOnce/handoff#same-words-different-labels) | “Show prices in BTC” appears in the prompt only when labeled as a preference. |
| [What if two defaults conflict?](https://github.com/TaughtOnce/handoff#two-default-currencies) | The original selector keeps both. A separate experiment waits for a choice between USD and BTC. |

[Run the examples](https://github.com/TaughtOnce/handoff#run-the-example) · [Read the changelog](https://github.com/TaughtOnce/handoff/blob/main/CHANGELOG.md) · [Suggest a fictional case](https://github.com/TaughtOnce/handoff/issues/new?template=example.md)
