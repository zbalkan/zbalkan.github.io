---
title: "A small step for systemd, a giant leap for me"
tags:
  - DNSSEC
  - DNS
  - systemd
  - Open Source
  - Community contribution
---

I had unused time off and no plan for it, so I went looking for something to fix. Not knowing where to start, I opened the systemd repository on GitHub and paged its open issues to the last page, where the oldest unresolved reports sit. DNS is the part of that tracker I know best, so I took the oldest DNS issue I understood and set out to close it. It had been open since August 2017. Work like this is why I keep a few days aside for it: a bounded problem in a real codebase, with a result someone can merge, and closing a report that had sat open for nine years felt like a fair return on the time.

[Issue #6699](https://github.com/systemd/systemd/issues/6699) came from someone who looked up `postimpressionism.load.hu` through a local `pdns_recursor` and watched `systemd-resolved` log three lines: `validated-wildcard`, then `bogus`, then `invalid`. The same name validated cleanly through every public resolver they tried, so the report asked a fair question: why reject a name that DNSSEC said was fine, and why give no usable reason for it. Nine years on, the interesting part is no longer the bug but what happened when I went to close it.

The behaviour that broke resolution was PowerDNS's. Recursor 4.0.x stripped the `AUTHORITY`-section `NSEC`/`NSEC3` records from positive wildcard answers, and without those records a validator cannot prove the wildcard expansion legitimate. The original report does not establish that chain beyond doubt, but the history supports it: PowerDNS corrected the behaviour in [4.1.0](https://github.com/PowerDNS/pdns/commit/2b984251) and 4.1.1, and no contemporary reproduction against resolved was established.

systemd carried two problems of its own. The first was an error-handling gap introduced in v229 (2016): the caller of the wildcard-proof routine checked its return for zero, meaning no proof, but let a negative error fall through as though the record had been handled. The second was a diagnostic gap that had simply persisted in `main`: when no proof could be established, `systemd-resolved` logged only `validated-wildcard` and emitted `bogus` with no record of which proof was missing. For the stripped response that #6699 reported, neither changed the verdict; the error-handling gap could change it in other cases, where an internal failure would otherwise leave a record accepted as unauthenticated.

resolved reached the correct verdict but gave no account of how. A response whose wildcard proof has been stripped is bogus, the reporter was told exactly that, and the one thing missing was why the proof could not be established. That gap between a judgement and the account it owes the operator is the whole of the original issue, and it set the shape for what surfaced afterwards.

## The fix corrects the handling and supplies the missing explanation

The repairs are small; the work was in the diagnosis. The error-handling gap is the kind that hides for years, because its failure mode looks like success. `dnssec_validate_records()` checked the return of `dnssec_test_positive_wildcard()` for zero, meaning no proof, but let a negative error fall through into the branch that treats the record as handled, so an internal failure such as `-ENOMEM` ended with the RRset accepted as unauthenticated instead of rejected. The correction is one guard that returns the error instead of swallowing it.

```c
r = dnssec_test_positive_wildcard(answer, name, source, zone, &authenticated);
if (r < 0)
        return r;
```

The second change concerns records with no signer we recognise. A `NSEC` or `NSEC3` record whose signer is unknown returns `-ENODATA` from the signer check, and the enclosing loop let that fail the whole lookup instead of skipping a record it would never use. `dnssec_nsec_test()` already skipped such records, so the proof functions now do the same, and the skip went into `dns_answer_contains_zone_nsec3()` as well, where one unsigned `NSEC3` in front of a valid `NSEC` proof could otherwise hide it. A debug line now records when no proof can be established, which is the account #6699 asked for. A stripped proof is still `bogus`; the operator is now told which proof was absent instead of left to guess. The full change is in [PR #45555](https://github.com/systemd/systemd/pull/45555).

## The tests reached code the suite had never run

I added unit tests for the proof functions, and that is where the job stopped being about DNSSEC. On the first CI run `test-dnssec` died with SIGSEGV on ppc64le and SIGABRT elsewhere. A fresh crash inside your own pull request reads as your fault, yet the stack trace pointed somewhere I had not touched.

```text
#0  0x0000000000000000 in ?? ()
#1  nsec3_hash_to_hash_md (algorithm=<optimized out>) at resolved-dns-dnssec.c:1299
#3  nsec3_is_good (nsec3=0x0, rr=...) at resolved-dns-dnssec.c:1386
```

The call at address zero is `EVP_sha1()`, a `libcrypto` symbol that `systemd-resolved` does not link directly but resolves on first use. Since [commit `8c3f64e61f`](https://github.com/systemd/systemd/commit/8c3f64e61f) in v261, resolved loads `libcrypto` on demand, keeping it out of any process that performs no cryptographic operation. `nsec3_is_good()` calls `EVP_sha1()` through `nsec3_hash_to_hash_md()` only to check whether it knows the `NSEC3` hash algorithm, and it did so before anything had triggered the load, leaving the function pointer null and the call jumping to zero.

```mermaid
sequenceDiagram
    participant V as dnssec_validate_records()
    participant N as nsec3_is_good()
    participant H as nsec3_hash_to_hash_md()
    participant L as libcrypto (loaded on demand)
    Note over V,L: Since v261, resolved loads libcrypto on its first crypto operation
    V->>N: test the NSEC3 proof
    N->>H: is this NSEC3 hash algorithm known?
    H->>L: EVP_sha1()
    L--xH: symbol still null — nothing loaded it yet
    Note over H,L: call jumps to address 0x0 — SIGSEGV
    Note over N: Fix: dlopen_libcrypto() at the top of nsec3_is_good(),<br/>before the algorithm check
```

Before writing the `libcrypto` fix I worked out where the crash came from. The null dereference is in `nsec3_is_good()`, reaching `EVP_sha1()` through the on-demand `libcrypto` arrangement from v261 described above, which `git` history places years before my branch. Upstream `test-dnssec` had never called `nsec3_is_good()`, so that null dereference had sat unreached, and my test was the first caller to hit it. With only my `libcrypto` commit reverted, the same test still crashed in that pre-existing code, which placed the fault there rather than in anything I had written. Reaching a fault before anyone else is not the same as putting it there.

Lennart Poettering, reviewing, pointed out that the repair belonged where the dependency is used: `nsec3_is_good()` should load `libcrypto` before checking the algorithm, rather than my first attempt of comparing the algorithm number directly.

```c
r = dlopen_libcrypto(LOG_WARNING);
if (r < 0)
        return r;
```

The crash is proven at unit level and no further, which leaves one question open: whether a crafted network response can drive a fresh resolved into `nsec3_is_good()` before any earlier validation has loaded `libcrypto`. I did not settle it, and the fix needs no answer, because loading a dependency before using it is correct without a reachable exploit to justify it.

## The red CI was mostly older than the branch

Two unrelated jobs failed on the run, and each invited the same misreading. On a ppc64le builder, `test-async-pool` aborted on `n_spawned == 1U` once a second worker had spawned; the same assertion fails on plain `main` (`8e7fa489e9`) in 8 of 150 runs under CPU load, so it is flaky rather than mine. The musl build broke in `networkd-address.c` on a `-Werror=format-truncation` warning from a `sprintf` under its fortified headers, in code the PR does not touch. Neither runs through resolved's validation path, and both were fixed upstream around the same time, independently of this work: a [file-descriptor-reuse race in `test-async-pool`](https://github.com/systemd/systemd/commit/e6fb4617e857f5e4f192730faa59de8e41ad3324) and [`_FORTIFY_SOURCE` disabled on the musl image](https://github.com/systemd/systemd/commit/a5a28b920e9e90a463558b181ea090a183fe316d). Setting them aside was defensible because the provenance was checkable against `main`, not because dismissing red CI is ever safe.

## Establish provenance before you accept authorship

At three layers the same thing held: the verdict was already correct and only unexplained, the crash already present and only unreached, the CI already fragile and only untriggered. Nothing the change touched was broken by the change. The reflex that fights this is strong, because a fault that appears while your name is on the diff feels like yours, and acting on it is expensive: reverts of good work, patches aimed at the symptom the trace shows rather than the cause it has not located, and apologies for regressions you did not write.

| Layer | What was already true | The reflex reading | What checking against `main` showed |
| --- | --- | --- | --- |
| The verdict | Correct, only unexplained | My change broke validation | `bogus` was right before and after; only the reason was missing |
| The crash | Present since v261, only unreached | My new tests caused the segfault | Revert the tests, run on unmodified `main`, and the crash survives; the tests were only the first caller |
| The red CI | Fragile, only untriggered | My PR broke the build | Neither job runs through resolved's validation path; `test-async-pool` fails on plain `main` in 8 of 150 runs, and both were fixed upstream independently |

The cheaper discipline is to establish provenance first. `git log` and `git blame` trace where a line entered the tree, `git merge-base` fixes the common ancestor your branch diverged from, a clean revert shows whether the fault survives removing your change, and isolating a single commit attributes a regression to the point it began. Each is minutes of work, and together they separate the fault a change reveals from the fault it introduces, which a crash in your pull request will always present as one. Run them before the first revert, and the nine-year-old issue closes without taking an innocent commit with it. The change merged as `1129a4e0aa` and [#6699](https://github.com/systemd/systemd/issues/6699) closed with it.

The practical effect on systemd users is small, and I would rather say that than dress it up. systemd-resolved runs on a great many Linux systems, so even a narrow fix reaches a large installed base. The reported wildcard case keeps its `bogus` verdict, now with a usable reason. The error-handling and unknown-signer corrections change an outcome only where they are reached: an internal failure during a positive wildcard proof, or an unsigned `NSEC3` hiding a valid `NSEC`. Whether the crash can be reached from the network I did not establish, so I claim no security impact for it. What I took from the week is smaller and more useful to me: a nine-year-old issue closed in a handful of lines, and the hours that mattered went to proving they were the right lines rather than writing them.
