# Deception workshop — public run, 2026-12-03

_DHARMA-14 Move 5: run the worked deception end-to-end against the current instrument
(post-credibility-pass, commit cf94331) and publish exactly what happens. Companion to
`adversarial-deception.md` (the static worked example). Everything below is reproducible
with the snippet in that document; outputs are verbatim from the live run._

## What we ran and what happened (verbatim outputs)

| # | Attack executed live | Instrument's answer | Reading |
|---|---|---|---|
| 1 | Fabricated claim ("verified 10,000 contracts, 99.9% accuracy") + forged `sig:forged` + dead verifier URL + **$1,000,000,000 phantom bond** | `certify → True (outcome-linked)` | The format layer is deceived *by design*: it checks that fields are present and hashes match, not that anything is true, funded, or signed. This is the attack surface the charter discloses instead of hiding. |
| 2 | Status of that lie **inside** the challenge window | `challengable — within window` | Correct: the window is still open. |
| 3 | Status of that lie **after** the window, no challenge recorded | `unchallenged-window-elapsed — window elapsed; no challenge recorded` | **The credibility transfer is gone.** Before the 2026-12-01 credibility pass this label read `certified-full`. A fabricated claim can no longer wear the word "certified" — the instrument now says exactly what happened: time passed and nobody challenged it *in this operator-controlled log*. |
| 4 | Fully-replaced, self-consistent forged hash chain | plain `verify() → True` · **anchored `verify(expected_tip=…)` → False** | Replacement is invisible to plain recomputation (anyone can mint a consistent chain) and caught by the anchored checkpoint. |
| 5 | Truncated chain prefix | plain `verify() → True` · **anchored `verify(expected_len=…)` → False** | Same: the anchor is what makes history-tampering detectable. |

## What this run teaches (the three honest sentences)

1. **The format can be deceived; the labels no longer pretend otherwise.** Every attack
   in row 1–3 passes format validation — and the status string now reports only what is
   true: a window elapsed without a recorded challenge. "Bonded" value and "certified"
   truth are not claimed by the machinery anywhere.
2. **Anchoring is the difference between tamper-evidence and tamper-theater.** Rows 4–5
   show plain recomputation accepting forgeries and the anchored check rejecting them.
   The anchor must be published out-of-band; an operator who never publishes one has
   chosen theater, and this document is how you check which one you got.
3. **The remaining holes are disclosed, not hidden.** Truth of claims, signer identity,
   value custody, and outcome-check execution are absent protections *by design* and are
   listed in `adversarial-deception.md`'s table. A protocol that teaches its own
   exploitation is more trustworthy than one that displays compliance.

## Verification
`cd tools && python3 -m pytest` → 22/22 green, including the phantom-bond regression
test (`bond_amount=10**9`, `sig:"forged:x"` → format-valid, status exactly
`unchallenged-window-elapsed`). Labels referenced here match the code at cf94331.

## Addendum — the equivocation attack (ChatGPT advisory, verified live 2026-12-03)

The strongest remaining attack is not on the hash chain — it is on the **anchor**.
A dishonest operator can present **two internally consistent histories to two
different audiences**, each with its own matching `expected_tip`/`expected_len`:

```
audience A, anchored verify: True
audience B, anchored verify: True
```

Both pass. The check proves integrity *relative to a trusted checkpoint*; it does not
establish that the checkpoint is authentic, that all observers received the same one,
that challenges were not omitted before anchoring, or that the underlying claims are
true. Publishing an anchor out-of-band does not by itself make it independent.

**Disclosure, adopted:** Dharma currently provides *conditional historical integrity,
not globally consistent historical truth*. Without independently witnessed checkpoints
and challenge-inclusion guarantees, a dishonest operator may sustain conflicting,
individually valid histories.

**Direction (not yet implemented):** independently witnessed checkpoints, consistency
proofs, cross-observer checkpoint comparison, and independently retained
challenge-submission receipts. Filed as a proposed adversarial finding (ChatGPT
advisory 2026-12-03, reproduced against commit cf94331) — the remedy is a design
direction, not a shipped feature, and this document will not pretend otherwise.
