# Changelog

## 0.5.0

SDK 0.38.0, contract 31: runs on a core of contract 31, which refuses older plugins.

## 0.4.1

SDK 0.37.0: waits for a lost sidecar; its storage is read once registered,
on an instance run as shards or with a standby pod the shard's own folder.

SDK 0.37.1: a raw record kept from two threads at once waits instead of being dropped.

## 0.4.0

On open-meridian 0.36.0, contract 30, on core aae501d's harness (chart
0.1.538); `meridian` 0.1.60 in the check. What the plugin records is
unchanged.

- **Treasury's terms in words** (ruling 1032): each dataset's
  `licence_default` is gone, and `terms_and_pricing` says Treasury's daily
  rates are free, need no key, are US government work Fiscal Data allows
  reused commercially, with no attribution required. Shown on Data sources
  and in the Datasets page's row details (the page's own default-terms line
  is gone: the SDK's row shows the words). The licence a deployment admin
  sets is the one enforced; the plugin states none.
- **A gap recovered by backfill** (`gap_recovery`): Treasury serves each
  curve's history, so the lake asks for the days again. No
  `sessions_calendar_id`: a curve is published once a day, in no session.
- **Row keys checked against the lake's rule 5** (ruled 2026-11-12): every
  rate is made by the SDK's `rates.Feed`, keyed by the curve, the kind, the
  tenor, the convention, the business date and the curve's record, valid
  over that day; a rate Treasury corrects is restated under the same key,
  so neither its valid time nor its first subject can change.
- e2e: core lists each dataset with Treasury's terms in words.
- `meridian plugin migrate --to 0.36.0` moved the pins (the base by digest,
  `meridian` 0.1.60) and wrote the licence as words, rewritten by hand.
- Core's runtime and harness images at `aae501d`, by digest.

## 0.3.0

On open-meridian 0.35.2, contract v29 (rulings 1001 to 1005 and 1009 to 1023:
each role one class), on core v29's harness.

- **Each role one class:** `Feed` is the data role's class
  (`meridian.roles.data.Role`), its acts made on itself, and the SDK's
  `Wants`, `rates.Feed` and `Latency` given it (ruling 1023). `__main__`'s
  `Lake` registers it with `meridian.run`, which delivers the settings to
  `on_settings` before anything is heard, hands it the lake's wants, serves
  the pages and sets the figures; its hourly check and history, tending,
  the licences' read and the feed delay's report are its `run`, started
  again after a backoff should it fail. The hand-wired tasks and signal
  handling are gone.
- **The settings, typed:** `on_settings` receives the declared class, whose
  `.values` (open-meridian 0.35.2) holds the storage kind's window settings
  beside its fields, read as before.
- **Tests and preview:** the role class bound to the suite's `Recorder`
  (`recorder.bind`), what it hears handed by `recorder.hear`.
- **e2e:** the reader a role class run with `meridian.run_async`.
- **The pins:** open-meridian 0.35.2 and plugin-python:0.35.2 by tag and
  digest (`meridian plugin migrate --to 0.35.1`, then `--to 0.35.2`); core v29's runtime and
  harness at `1ae36f0` (chart 0.1.339) by digest; `meridian` 0.1.57 in
  check.yaml (was 0.1.52).

## 0.2.1

SDK 0.33.4: raw-record writes and enum conversion fixes (ruling 937).

- **The pins:** open-meridian 0.33.1 to 0.33.4, and plugin-python:0.33.4 by
  tag and digest (`meridian plugin migrate --to 0.33.4`: only the pins move),
  and the pin README.md states beside them.

## 0.2.0

On open-meridian 0.33.1, contract v28 (plugin-common-v28), on core v28's
harness.

- **A day's published time** (decided under the working agreement
  2026-10-26, after plugin-ny-fed's): Treasury states none. A day first
  stated by an hourly read on its own day, the read before (within 70
  minutes) not having stated it, is stated `published` at that read -- the
  first read that saw it, so the true publication can be up to an hour
  earlier. A day found later (a process's first read, after a pause, the
  history, a want, a past day) states none. The time is noted beside the
  rate's first answer (raw.py), so a rate read again, in this process or
  the next, states the same. Tested both ways (tests/test_published.py).
- **The feed delay, reported** (ruling 518, required again from contract
  v28): each rate recorded unasked or for a standing want has its age at
  the edge recorded from that time (`roles.Latency` on the SDK's `Wants`),
  reported every 10 seconds (`ReportLatency`); `reports-its-feed-delay` is
  presented on 22 October's par curve appearing between two reads.
- **The suite's v28 cases:** option chains, filings and the quality of
  quotes not presented, the SDK's `RATES_NOT_PRESENTED`.
- **`meridian plugin migrate`** (to_0_33_0, to_0_33_1): e2e/reader.py's
  SubjectRefs are `meridian.SubjectRef` (ruling 599).
- **The pins:** open-meridian 0.33.1 and plugin-python:0.33.1 by tag and
  digest; core v28's runtime and harness at `8def82a` (chart 0.1.313) by
  digest; `meridian` 0.1.52 in check.yaml (was 0.1.51).

## 0.1.0

The US Treasury's daily interest rates as a data plugin, on the lake's rates
slice (contract v27, SDK 0.32.2; spec/a-public-rates-and-filings-data-plugin,
`plugin-us-treasury`, rulings 343 to 349).

- Three datasets of rates: `ust_par` (the par yield curve), `ust_real` (the
  real par yield curve) and `ust_bills` (the bill rates), read from
  Treasury's daily Treasury rates files with no key, through the SDK's
  `roles.data.rates` helpers. Each curve is the platform's seeded
  referential record named by Treasury's title under `ustreasury`; its
  points are rows, each with its tenor as Treasury labels it, its kind and
  its convention; a bill's discount rate and coupon equivalent two rows a
  tenor.
- Pushed hourly from the current months, a correction the same row's next
  version; each curve's history read back on the first run, to 1990, 2003
  and 2002; a past day pulled when the lake wants it.
- Raw responses kept from day one, as the SDK's storage settings say; each
  rate names the answer it was first read from, so a rate read again is the
  same row.
- The data role's Connection (with Sources) and Datasets (with Lag and
  Records), each a read tool; terms as US government work.
- The data suite at v27: the rates cases Treasury presents mapped, the rest
  not presented with why (the SDK's `RATES_NOT_PRESENTED`, ruling 538), the
  latency cases waiting for v28 (ruling 518).
