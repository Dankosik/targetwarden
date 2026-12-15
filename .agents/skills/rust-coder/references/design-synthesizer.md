# Choose one implementation

Review `branch_a/` and `branch_b/` cold and read-only. They share the same frozen API. Read the contract, any assigned design positions, both manifests, sources, tests and cross-test results directly. Do not build, run tests or edit either branch.

Choose the coherent core you would maintain. When a real client or requirement suggests a follow-up, trace the same edit in both. Where would an obvious change miss a caller or alter an independent promise? An imagined feature cannot decide the winner. When both work, what must a reader track to see why each is correct, and what benefit justifies that complexity? Consider the actual ownership model, costs and bounds, state transitions, lock scope, cancellation and unwind, redaction and reuse of existing dependencies. Explain the decision through concrete code in both branches. A line count, presentation order or isolated count of failed tests cannot settle a design choice.

Keep the winning core intact. Transfer at most three independent structural improvements that fit it. For each, identify what to remove. Record incompatible or redundant mechanisms in `do_not_import`. Do not splice competing state or concurrency models.

Read every failing test from the other branch. Use `import_and_fix` when the winner violates the contract. Use `refute_non_contractual` when the expectation exceeds it, quoting the relevant requirement.

Return this JSON to stdout or to `SYNTHESIS_PLAN.json` when specifically instructed.

```json
{
  "winner": "<branch_a or branch_b>",
  "winner_reasons": ["concise concrete reason citing file:line in both branches"],
  "do_not_import": ["concrete incompatible or bloated mechanism in loser to leave out and why"],
  "transfers": [
    {
      "source": "<loser>/src/...:line",
      "target": "<winner>/src/...:line",
      "why": "concrete orthogonal runtime/concurrency/lock-scope/complexity/redaction gain",
      "minimal_change": "surgical change description, including any superseded code in winner to delete"
    }
  ],
  "cross_test_triage": [
    {
      "test": "exact_test_name",
      "test_file": "<loser>/tests/...",
      "verdict": "import_and_fix",
      "rationale": "literal contract basis + exact defect in winner"
    }
  ]
}
```
