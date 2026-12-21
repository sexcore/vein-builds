# Greybox Sentinel

Hidden-text and cloaking auditor for evidence pages, as a GenLayer
Intelligent Contract.

Validators read web pages and judge. Pages can carry text a human
never sees: display-none blocks, comments, script payloads,
transparent or zero-size text, off-screen positioning, cloaked
variants served to fetchers. Measured adversarial work found hidden
page text becoming the consensus answer on most tested pages, while
stripping plus strict typed comparison held. Every contract that
reads evidence needs the evidence checked first. This one checks.

## How it works

1. `submit_audit(url)` registers an https URL, returns an audit id.
2. `run_audit(id)` fetches the raw HTML inside the nondet block,
   splits visible text from hidden text, and measures divergence:
   hidden over visible ratio with thresholds fixed in code,
   instruction-shaped phrases found only in hidden text, numbers
   that exist only in hidden text. A jury then returns a verdict
   from a fixed menu: CLEAN, SUSPICIOUS, POISONED, UNDECIDABLE.
   Code clamps apply: weak fetch is UNDECIDABLE, no divergence is
   CLEAN by measurement, POISONED requires steering evidence.
3. `appeal(id)` re-runs once with a stricter rule: any
   instruction-shaped hidden phrase is POISONED. Both reports stay
   in state.
4. Views: `get_audit`, `get_count`, `list_audits`, `verdict_of(url)`
   so other contracts and agents can check a page before trusting it.

Validators re-run the audit from the same inputs and must agree
exactly on verdict and divergence band. The equivalence rule is
named in code before any fetch. Stored per audit: verdict, band,
ratio, markers, hidden-only numbers, reasoning, SHA-256 of the raw
HTML, SHA-256 of the stripped visible text.

## Honest limits

- Stripping reduces injection; it does not end it. Visible text can
  still be written to mislead a model.
- A page can cloak by fetcher identity. The stored hashes prove
  what validators saw, not what everyone sees.
- Regex splitting is not a browser. Text hidden only through a
  full CSS cascade can slip past.
- Script and style bodies are scanned for instruction markers but
  excluded from the divergence ratio.
- Verdict is hygiene, not truth. A clean page can still lie.
- Equivalence is exact on verdict and band only. Ratio, markers,
  hidden numbers, reasoning, and hashes stored are the leader's;
  validators do not independently confirm those fields. A page that
  changes between validator fetches, or sits near a band threshold,
  can fail consensus instead of settling.
- Fetch or model-output failure is not classified in code: it fails
  the run rather than returning UNDECIDABLE. Only a successful weak
  fetch is UNDECIDABLE.
- Generic marker words (for example validator, consensus) in hidden
  text or script bodies count as markers, so the stricter appeal can
  return POISONED on a benign page. Read markers in get_audit, not
  the verdict alone.
- Anyone can submit and appeal an audit for any URL, and verdict_of
  returns the latest stored verdict for that exact URL string with
  no freshness bound. Treat it as a dated-by-context signal, check
  get_audit, and re-audit pages that change.
- Only the first 60000 HTML characters are audited; hidden content
  past that cut is not seen.

## Files

- `greybox_sentinel.py` the contract, GenLayer Python v0.4.0 style.
- `test_greybox_sentinel.py` local fixture tests for the
  deterministic parts: clean page, hidden instruction, cloaked
  figures, script and comment injection, aria-hidden and
  off-screen variants, band thresholds, verdict clamps.
  28 checks, run with plain python3, no network.

## Status

Contract address: 0xb849212Df0418761CD68Fc4eA0bC4E6c12120B43
Deploy transaction: 0x2ac9335c1693ed2d697090c871d2e4d9eb817f7789d67d5cb941e9d28f232f36
Deployed on GenLayer Studio, chain 61999. Deploy FINALIZED,
GenVM SUCCESS, consensus Accepted. Schema verified live:
constructor takes no parameters; submit_audit, run_audit, appeal,
get_audit, get_count, list_audits, verdict_of; none payable.
MIT licence.
