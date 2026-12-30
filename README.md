# TaughtOnce

**Which instructions should your next AI inherit?**

“Use plain English” can follow you from one project to another. “Keep the pilot under $500” belongs to the pilot. But if you saved two default currencies, which one should the next tool use?

[**Handoff**](https://github.com/TaughtOnce/handoff) is our local Python prototype. It turns labeled notes into a prompt you can read before sharing. The examples use fictional data and run without an API key.

## Inside the experiments

| Question | What we observed |
| --- | --- |
| [Does the budget travel?](https://github.com/TaughtOnce/handoff#change-the-project) | The design review gets four instructions. Switching back to the pilot restores its budget as a fifth. |
| [Does an example become a preference?](https://github.com/TaughtOnce/handoff#same-words-different-labels) | “Show prices in BTC” appears in the prompt only when labeled as a preference. |
| [What if two defaults conflict?](https://github.com/TaughtOnce/handoff#two-default-currencies) | The original selector keeps both. A separate experiment waits for a choice between USD and BTC. |

[Run the examples](https://github.com/TaughtOnce/handoff#run-the-example) · [Read the changelog](https://github.com/TaughtOnce/handoff/blob/main/CHANGELOG.md) · [Suggest a fictional case](https://github.com/TaughtOnce/handoff/issues/new?template=example.md)
