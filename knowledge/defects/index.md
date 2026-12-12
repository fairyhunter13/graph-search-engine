# Defects

* [A project is not one build, so the overlay indexed one module of eight](a-project-is-not-one-build.md) - `overlay` invoked each indexer once, at the project root. An indexer resolves the build it stands in and no other, so on the Go monorepo scip-go saw 2 of 2012 Go files, covered 0% and was correctly refused. The tier was unreachable for every multi-module repository, and the refusal named the coverage floor rather than the cause.
* [A submodule is invisible to discovery, so initializing one buys no edge](a-submodule-is-invisible-to-discovery.md) - `_git_files` ran `git ls-files --cached --others --exclude-standard`, and `ls-files` lists a gitlink as one entry rather than descending into it. So a materialized submodule contributed nothing to the graph. Fixed 2026-08-30 by running the command once per gitlink. 2,584 PHP files across 22 worktrees entered the graph, and the resolver then failed to join most of them, which is a second defect this one was hiding.
* [The newest ledger row was not first](the-newest-ledger-row-was-not-first.md) - append stamped ts rounded to a millisecond and read sorted with reverse=True. A stable sort keeps the original order inside a tie, so the older row of a tied pair came back first.
* [scip-python drops cross-package references and exits
  0](scip-python-drops-references-and-exits-zero.md) - On a src layout it silently drops every
  cross-package reference, and a failed analysis is retried 100 times and then dropped. Every one
  of those paths writes an index and exits 0, so the coverage guard is the only thing that reads
  the difference.
* [The attester graded a literal, so the number that moved moved past it](the-attester-graded-a-literal.md) - `D-19` moved mean_scoped from 1.49 to 1.24 and one of seven copies was updated. The receipt the attester grades was a hand-written dict in test source, so it went stale with the claim and the two still agreed.
* [The overlay believed an artifact older than the file it described](the-overlay-believed-a-stale-artifact.md) - An occurrence is a byte range into the text the indexer read, and this tier writes at confidence 1.0 -- above every ranked candidate it replaces. A file edited after the artifact was written holds different bytes at the same range, so a stale span that still lands on a node is a wrong answer outranking the right one. `ingest` now skips a document whose file is newer than the artifact.
* [The overlay doubled its own implements edges on the second run](the-overlay-doubled-its-own-edges.md) - A call edge is keyed by its call site byte and replaces itself. An implements edge was keyed by nothing. A second ingest of one index inserted every one of them again, and the graph reported one interface twice.
* [An unreachable arm scored zero, and a failed run left a receipt that read as a measurement](the-unreachable-arm-scored-zero.md) - The two-engine receipt carried f1_lexical 0.0 against a claim of 0.412. Neither arm regressed: the coderag daemon was down, an empty result set scores zero, and the run wrote its receipt before the assertion that would have failed on it.
* [The daemon never saw a row another process wrote](the-daemon-never-saw-a-row-another-process-wrote.md) - `rearm_if_changed` had one caller, inside the watch loop and only after a prune. `graphrag index` enrols from the operator's own process, so a row added that way was watched only after a restart. Its changes were never indexed and its deletion was never seen.
* [Module identity is Python-shaped, so a Go or PHP import names nothing](module-identity-is-python-shaped.md) - `module_name` spells a module by dotting a file path, and an import row keeps whatever the language wrote. The two spellings agree in Python and Java and in no other language, so `import_edges` writes nothing and a receiver-narrowed call resolves external. 7 of 367 stores hold an IMPORTS edge, and 67.2% of every CALLS edge in the fleet lands on external.
* [Prune wiped the graph but kept the directory](prune-wiped-the-graph-but-kept-the-directory.md) -
  `prune --apply` called `store.wipe`, which unlinks graph.db and its WAL sidecars but leaves the
  directory. `unclaimed_stores` counts a directory, so the count never reached zero and every run
  listed the same orphans.
* [The overlay had nothing left to upgrade](the-overlay-had-nothing-left-to-upgrade.md) -
  `_rewrite_call` upgraded a call site only where a stored `CALLS` edge sat at that byte. Query-time
  resolution stopped storing cross-file call edges, so the tier could upgrade only the same-file
  calls it adds least to. The guard now reads `refs` too, and the derived hop skips a site the tier
  already decided.
* [The overlay writes an FTS column and never the
  index](the-overlay-writes-an-fts-column-and-never-the-index.md) - `_upgrade_node` writes
  `qualified_name`, which `nodes_fts` indexes, and there is no trigger. It is correct today only
  because the pass runs the overlay one line before `rebuild_fts`. Recorded, not fixed: the per-file
  rewrite is what exposes it.
* [Reclaim never reclaimed a page](reclaim-never-reclaimed-a-page.md) - `PRAGMA auto_vacuum` read 0 on 373 of 375 stores, so `PRAGMA incremental_vacuum` did nothing on any of them. The Gen-2 PHP app held 151 MB over about 9.7 MB of live data. The pragma takes only on a database whose header is not yet written, and every store older than the line ignored it.
* [The overlay ran on every save](the-overlay-ran-on-every-save.md) - A hinted pass on the Go monorepo took 29.6 s of work for one changed file, and the SCIP overlay was 49 s of a 58 s profiled pass. The overlay re-runs the indexer and re-reads 1.8 M occurrences whatever changed, so it has no per-file form. It now rides the unhinted reconciler, the way `reclaim` does.
* [The isolation probe and the daemon did not run the same
  experiment](the-fleet-wide-arm-loses-roots.md) - **Retracted 2026-09-01.** Two projects were
  reported as receiving no watch event when 375 roots are armed in one call. All 375 roots hold an
  inotify watch, the descent covers every directory, and 362 of 375 projects have zero ledger rows
  because nobody edits them. The isolation probe wrote a file the daemon's filter refuses and the
  bare library run had no filter, so the two experiments were not the same experiment.
* [A generated bundle was indexed as source](a-generated-bundle-was-indexed-as-source.md) -
  The web tree's hottest callee name is the single character `n`, at 90,156 CALLS edges, and that
  one store holds 28.7% of every reference row in the fleet. A `.min.js` suffix test refuses none of
  the six bundles measured, because two of them are pretty-printed. The rule that holds it is
  distinct-trigram diversity over the bytes.
* [The plan pair described a gate that was gone](the-plan-pair-described-a-gate-that-was-gone.md) -
  `832b1bb` cut the plan-pair block from the pre-push hook and both `docs/test-plan.md` and `ci.yml`
  kept describing it. Three days later 6 `done` rows named tests that no longer exist, 4 owned paths
  named deleted files, 26 tests no row names, and 1 dev row covered nothing. The gate is now a test.
* [A tally written in prose had no gate](a-tally-written-in-prose-had-no-gate.md) - Three audits in one day each corrected wrong figures in the same records, and each round wrote a new wrong one while fixing the last. Nine false claims in total. Every gate this repo runs — the suite, ruff, the upstream OKF validator and the plan-pair test — passes a sentence that counts wrong, because none of them reads a number written in prose. Nothing grades a tally written in prose now; the class is held by nothing but a reader who recounts.
* [A start with several homonyms answered for one of
  them](a-start-with-four-homonyms-answered-for-one.md) - `_resolve_start` read `find_symbol` with
  `limit=1` and took the first row, so a question about a name was answered for whichever
  definition FTS ranked first. `ambiguous` stayed 0, because it counts the candidates of each edge
  and not the candidates of the start. FTS also matched 25 `package:` module rows for one query,
  and the default limit of 20 let them crowd out the 4 methods that carry the name.
* [An empty caller list carried no reason, on a corpus that holds 17 references to the name](an-empty-caller-list-carried-no-reason.md) - A caller question walks back through resolution, so a reference the resolver cannot place is never counted. The answer was an empty list with a capability report that named no gap, which is the confidently wrong answer this engine's own module docstring says it exists to avoid.
