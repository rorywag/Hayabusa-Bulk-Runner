# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Run-meta's `SchemaVersion` is now 10. `Hayabusa` gains `Sha256`, the hash of `hayabusa.exe`, and a new `RECmd` record holds the path and hash of `RECmd.exe` when host identity is read, so a record shows exactly which binaries ran.
- Tested against Hayabusa 4.4.0, which passed the compatibility self-test. A run with 4.4.0 no longer starts with the notice that the version wasn't tested, and a run with 4.3.1 now does. 4.4.0 only exits nonzero after a partial read when it's scanning images with its new `--vhdx` or `--e01` options, which the tool doesn't use, so a folder with one log Hayabusa can't read still ends Completed, as it did with 4.3.1.
- Tested against Hayabusa 4.5.1, which passed the compatibility self-test. A run with 4.5.1 no longer starts with the notice that the version wasn't tested, and a run with 4.4.0 now does. 4.5.1 writes binary GUIDs in event fields with braces and raises the severity of some 4719 alerts from low to high, so detection counts can differ from an earlier run on the same evidence. Nothing the tool reads from the timeline has changed form, so the dashboard and the combined timeline work as before.

### Security

- A differencing VHD or VHDX is refused before it's hashed or mounted, since attaching one makes Windows open the parent image it names, wherever that is. The tool reads the image's own format headers to tell, treating every offset and length in them as untrusted, and refuses an image whose headers don't parse cleanly or don't match its extension. The same goes for an image extracted from a ZIP, and a refusal fails that host only.
- The tools and the rules folder are refused at startup when they're inside InputRoot or OutputRoot, or given as a UNC path to a network share. Before, a config could point RECmdPath at a file in the evidence, which would then run with the analyst's rights. `-HayabusaPath` must also name an `.exe`, so a batch file wrapper is refused.
- A full-disk image, with its event logs at the volume root, is now read from its `winevt\Logs` folder only. A real Windows volume holds junctions that resolve against the analyst's own drives, and Hayabusa follows links as it walks a folder, so given the whole volume it could have read logs from this machine as the host's. The Mount step says when this applies, with a note under it that event logs moved elsewhere on the volume weren't read, and every other layout is read as before. The volume pick also ignores a `Windows` folder that's a link.

## [0.12.0] - 2026-11-03

### Added

- A combined timeline, `combined_timeline.csv` in OutputRoot, holding every included host's Hayabusa timeline in one file in time order, so it opens anywhere a single Hayabusa timeline does. It takes the same hosts the dashboard counts, Completed or CompletedWithErrors with a timeline the rollup could read, and copies each row byte for byte as Hayabusa wrote it, merged on the UTC Timestamp `-U` gives, with ties kept in the manifest's order. It's streamed, so memory stays flat however large the run is. When the hosts' columns differ nothing is written, and the warning names each set of columns with its hosts. A Timestamp that isn't in Hayabusa's UTC form, or a host's file out of time order, stops it the same way and names the host and the line, and any earlier file is left as it was. It's written through a temporary file, never through a link, and only when there's the space. A computer name shared by two collections is warned about, since those rows can't be told apart. The run also says which collections aren't in it, so a timeline covering 35 of 40 hosts never reads as the whole case. The closing line and the dashboard give the coverage, and one warning names the collections left out, grouped by why. It's built with the rollup on every run and by `Invoke-HayabusaRollup.ps1`, and the dashboard links it with its row count. `CombinedTimeline = $false` in the engagement config turns it off.

### Changed

- Run-meta's `SchemaVersion` is now 9. Its `Rollup` record, which the `-PassThru` object carries too, has the combined timeline's path, row count, host count and any error, in `CombinedTimeline`, `CombinedTimelineRows`, `CombinedTimelineHosts` and `CombinedTimelineError`, along with `CombinedTimelineCollections`, the number of collections in the manifest, and `CombinedTimelineLeftOut`, the ones not in it with their reasons.

### Security

- Every file the tool writes through a temporary file, the triage CSVs and both dashboards among them, now refuses a link or junction at the file or at its temporary path. It's judged from the entry's own attributes, so a link whose target is gone is caught too. Before, a link at one of those paths could have sent the file somewhere else.

## [0.11.0] - 2026-11-01

### Added

- Live progress during long steps. A parent progress bar shows which host the run is on and a second one shows the step, so a 4 GB hash reports how much of the image it has read and a Hayabusa run shows how long it's been going and the last line it printed. The bars redraw about four times a second and follow `$ProgressPreference`, and they always come down when a host ends, even one that fails or throws. The image hash now streams the image in 4 MB blocks, opened read-only so nothing else can write to it meanwhile, and gives the same SHA-256 as before.
- A run log. Every run writes the same lines as the console to `_runs\run_<time>_<RunId>.log`, with the same time and RunId as its run-meta, as plain UTF-8 text timestamped in UTC with the warnings in it too. It's written in quiet mode as well, and line by line, so it can be followed while the run goes. An `-IdentityOnly` run gets a RunId just for its log. The log's path is in run-meta as `RunLog` and in the `-PassThru` object as `RunLogPath`, and a log that can't be written, such as one under a `_runs` that is a link, is warned about once and never stops the run.
- `-PassThru`, which returns the object the script used to return every time, now with `RunLogPath` in it.
- Host identity rebuilds the registry hives and transaction logs a Velociraptor offline collector stored sparse. Such a file has its unused holes taken out and a JSON index beside it, `<name>.idx`, mapping its data back to the original offsets, so read as stored its offsets are wrong and RECmd couldn't parse it, and the host came back `NoRegistryHives` or `Partial`. A hive or log with an index is now rebuilt at its original size in the work folder before RECmd reads it, with each file checked on its own. A file without one, as KAPE collects it, is copied byte for byte as before. The recorded SHA-256 is of the file as collected, and `Rehydrated` and `RehydratedTransactionLogs` on each hive's entry show what was rebuilt, so the identity file's `SchemaVersion` is now 2. Version 1 files are still read. The index is treated as untrusted: values that aren't whole numbers in range, or a size over the hive limit, are refused, nothing is read past the end of the stored file, and a hive or log whose index can't be used is copied as collected with a note.

### Changed

- The console output is laid out to read at a glance. A run opens with a header giving the version and mode and where it reads from and writes to, then a `Before the run` section when there's something to say first, such as a ZIP the tool can't extract. Each host's header line is written when it starts, with its type and the size of an image, so the lines about a host, its warnings included, sit under it, and each step gets a line as it finishes with its result and time, then a closing line gives the host's status and total time. A summary table ends the run, followed by the counts, the total time and where each dashboard and the run log are. The layout fits the window, or 120 columns when the output is redirected, and `COLUMNS` set to a whole number between 60 and 500 overrides both. Status words are coloured, unless `NO_COLOR` is set or the output is redirected. Warnings keep their text and still reach `-WarningVariable`.
- The script no longer returns an object unless `-PassThru` is given, so a run ends with its summary instead of a table of the object. A script that reads what the run returns needs `-PassThru` added. Run-meta's `SchemaVersion` is now 8, for its new `RunLog` field.
- Tested against Hayabusa 4.3.1, which passed the compatibility self-test. A run with 4.3.1 no longer starts with the notice that the version wasn't tested, and a run with 4.2.0 now does.

### Security

- Everything the run shows on the console, puts in a progress bar or writes to the run log passes through one sanitiser first. Computer names, user names, network names and Hayabusa's own output come from the evidence, so a crafted one could carry escape codes that rewrite what's already on screen or set the window title. The sanitiser strips escape sequences and every other C0 and C1 control character, DEL included, along with every character in the Unicode format category. That takes out the bidi overrides and isolates and the invisible ones such as the zero-width space and the byte order mark, so a computer name with one hidden inside can't pass for the real one. Line breaks become spaces and the length is capped. Collection names and paths go through it too.

## [0.10.1] - 2026-10-27

### Fixed

- Host identity now finds the registry hives in a Velociraptor offline collection, which keeps them at `data\uploads\auto\C%3A\Windows\System32\config`. The search went only three folders below the collection root, so such a collection was recorded as `NoRegistryHives` with its hives present. It now goes up to six, and still stops at the first level holding hives, so a KAPE collection is searched no deeper than before.

## [0.10.0] - 2026-10-21

### Added

- `Profile` accepts any output profile the Hayabusa binary offers whose columns include `Level`, `Computer` and `RuleTitle`, the columns the triage dashboard reads, not just `standard` and `verbose`. The list is read from `config\profiles.yaml` beside `hayabusa.exe` at startup, checking each profile's column headers. A profile Hayabusa doesn't offer is refused, naming the ones it does, and so is one whose columns lack one of the three, naming the column it lacks. If `profiles.yaml` can't be read, the run warns and allows only `standard` and `verbose`, as before. The default is still `standard`, and run-meta still records the profile used. The compatibility self-test has a new `profiles` check that lists which profiles a release offers and which of them the tool accepts.
- A host identity engine, `lib\HostIdentity.ps1`, reads a collection's computer name, domain, OS, time zone, local users and IP addressing from its SYSTEM, SOFTWARE and SAM hives with Eric Zimmerman's RECmd, and saves them per host as `<Collection>_identity.json`. It doesn't change how hosts are named in the manifest or the triage dashboard. RECmd is not downloaded: set `RECmdPath` in the engagement config. It runs against copies of the hives with this tool's own batch file, `lib\HostIdentity.reb`, applying the transaction logs in memory, and reads the active control set from `Select\Current`. A collection with no hives, such as one of event logs only, gives a `NoRegistryHives` result. Users are marked interactive, built-in or system, with accounts Windows manages, such as defaultuser0, WsiAccount and HelpAssistant, marked system. Password hints and security question answers are never read. Every interface is kept, newest lease first, and the newest leased one with an address and a network name is flagged as likely active, so a Hyper-V or WSL adapter, which has no network name, isn't taken for the real connection. Every time is UTC. The tests run the parser against synthetic RECmd output, and a compatibility test, on Windows with `RECMD_COMPAT_PATH` set, runs a real RECmd over throwaway hives built from made-up keys. See [Host identity from registry hives](docs/USAGE.md#host-identity-from-registry-hives).
- When the engagement config sets `RECmdPath`, a run reads each collection's host identity while the collection is extracted or mounted for Hayabusa, so nothing is extracted or mounted twice, and writes `identity_dashboard.html` beside `triage_dashboard.html`. Each host's progress line ends with its identity status. Reading identity never changes a host's status, its manifest row or run-meta, and a failure to read it is saved in the host's identity file while its triage results stand. Without `RECmdPath`, a run is unchanged.
- `-IdentityOnly` reads host identity without running Hayabusa: it extracts or mounts each collection as a normal run does, with the same ZIP limits and image hashes, reads its identity and writes `identity_dashboard.html`. It needs `RECmdPath` in the config, takes no `-HayabusaPath`, and writes no manifest, run-meta or triage files. A host whose identity is already Complete, or has no registry hives, is skipped unless `-Force` is given.
- `identity_dashboard.html` has one row per host: the registry computer name, OS and build, domain, time zone, the likely active address with its network name, and the interactive users, with the other interfaces, the built-in and system accounts and the notes folded under each row. A host with no registry hives, a partial read or a failed one shows that status rather than blank cells, and a value that wasn't read says so. It's static, with the triage dashboard's styles and Content Security Policy, and copies only the fields it shows from each identity file. A collection can no longer be named `identity_dashboard.html`.

### Fixed

- Removing a working folder, such as an extracted ZIP, no longer stops on a read-only file inside it, which Windows won't delete. If the delete is refused, the tool clears the ReadOnly attribute on everything in that folder, without following or changing a link, and tries once more.

## [0.9.0] - 2026-10-16

### Added

- Each disk image is hashed with SHA-256 just before its differencing disk is created and again after the differencing disk is dismounted and deleted. An image inside a ZIP is hashed as the extracted image that gets mounted. Both hashes and whether they match are recorded per host in run-meta, as `ImagePath`, `ImageSha256Before`, `ImageSha256After` and `ImageHashMatch` on each collection. Run-meta's SchemaVersion is now 7. If the hashes differ, the host is Failed with an "Evidence integrity check failed" error naming both, and the dashboard leads with a red notice. Each hash reads the whole image, so a large image adds a pause before and after its host, and the run says so at the start and before each hash. The README claimed this before-and-after hash, but only the integration tests took it.

### Fixed

- Run-meta is now written after each host finishes, not only at the end of the run, so an interrupted run keeps the record of every host it got through, including each disk image's before-and-after hashes. Those hashes were lost on exactly the crash they exist to account for. Each rewrite goes through a temporary file swapped into place, the same atomic write the triage CSVs use, so an interrupted write can't corrupt the record. `CompletedUtc` stays null until the run ends, which marks a run that didn't finish.
- The compatibility self-test now checks that Hayabusa actually read its sample event log, from the "Total events" count in the baseline run's summary. If the count isn't the sample's one event, a `sample` check fails and says the sample is at fault, not the release. Nothing checked this before, so a fault in the sample builder would have looked like a new Hayabusa release whose rule no longer fires.
- Some ZIP entry names use characters Windows won't allow in a filename, such as ?, *, a colon, a trailing dot or space, or a reserved name like aux. These used to slip past the startup check and then fail partway through the run with an "Archive refused, unsafe entry name(s)" message that read as if the archive were malicious. They're now caught up front when the input folder is scanned, with advice to extract the ZIP yourself and point the tool at the folder. A name containing | was already handled this way. Names that could write outside the extraction folder are a separate case and are still refused as unsafe, as are oversized and over-compressed archives.
- Each file extracted from a ZIP is now checked against the CRC-32 and uncompressed size the ZIP recorded for it. A damaged ZIP, with a flipped byte or data that ends short, used to extract without complaint, so Hayabusa scanned a corrupted or truncated log and the host came back Completed. Now that host is Failed with a message that the ZIP may be damaged, naming the entry, and the rest of the run carries on. The checksum is computed by a small class compiled once per session, the first time a ZIP is extracted.
- InputRoot is refused if it's inside OutputRoot, as OutputRoot inside InputRoot already was. The tool creates and deletes files under OutputRoot, and with InputRoot pointed at OutputRoot's `_diff` folder, for example images kept there by `-KeepArtifacts`, an input image had the same path as the differencing disk the tool clears before mounting, and was deleted.
- A host where Hayabusa exited 0 but wrote no CSV is now recorded as Failed, with Hayabusa's own error from stderr in Error, and is retried on the next run. It used to be recorded as Completed with no detections and a warning, and skipped on every rerun. Hayabusa does this when it stops on an error: for a `--timeline-start` it can't parse, 4.2.0 exits 0, writes no CSV, and prints the reason only on stderr. A run that matches nothing writes an empty CSV, which is still Completed with no detections. Hosts an earlier version already recorded this way stay Completed: find them by the warning "Hayabusa exited 0 but wrote no CSV" in `run_manifest.csv`, delete their rows and run again, or rerun everything with `-Force`.
- The compatibility self-test's FAIL line for a run that exits 0 with no CSV now gives Hayabusa's error from stderr, so the watcher's issue says why the run failed. Its note that the tool records a missing CSV as a failed host was wrong before this fix and is now right.

## [0.8.1] - 2026-10-15

### Security

- The compatibility watcher no longer runs the downloaded Hayabusa binary anywhere a token can write. The job that unpacks and runs it has a read-only token, held only by the steps that call `gh` before anything is unpacked. The issue is filed by a separate job on a fresh runner.

### Fixed

- A config that sets `RulesPath` to an empty value is refused at load. It used to fall back to the config file's own folder, so every host ran against the wrong rules with no warning.
- A host's log from an earlier run is removed as soon as the host is run again. A rerun that failed before Hayabusa started, for example an image that wouldn't mount or a ZIP over a limit, used to leave the earlier log, with its results summary, linked from the new Failed row.
- A Completed host whose timeline CSV the rollup can't read is now shown as Unreadable, with a red badge, in the dashboard and `triage_hosts.csv`, and is listed after the Failed hosts. It used to show a green Completed badge with blank counts and sort among the clean hosts. The manifest keeps the status the run recorded.
- `TimelineStart` and `TimelineEnd` reach Hayabusa in the documented `yyyy-MM-dd HH:mm:ss +00:00` form. An offset written as `+5:30` or `+0530` was accepted by the check but passed on as typed. It's now passed on as `+05:30`, the value that was checked.
- The dashboard only removes OutputRoot from a note where it starts a path. It used to remove it anywhere, so an OutputRoot of `D:\` turned "failed: disk" into "faile disk".
- The compatibility self-test now checks each filter is applied, not just accepted. Two runs are added, `-e critical` and `--include-tag` with a tag the sample's rule doesn't carry, and they and the `--exclude-tag` run fail if the sample is still detected. The `--exclude-tag` run used to pass either way, and nothing checked `-e` or `--include-tag`, so a release that accepted a filter but ignored it passed.
- The compatibility watcher files one issue per release and stays quiet until something changes. When the result flips it comments and retitles the issue to the new result, so the next run matches it instead of commenting again every week. Closed issues count too, so a release closed without adopting it isn't filed again. A FAIL whose failing checks change gets a comment naming the new ones, where it used to say nothing.
- Timestamps in the manifest, run-meta, logs, the dashboard and file names are written the same way whatever the Windows region settings. A locale with a different time separator used to write times like `10.20.30`, and one with another calendar, such as Thai, a different year.
- USAGE and the 0.7.0 notes said a `MinLevel` or `ExactLevel` of emergency, with the standard rules, matches nothing and the run carries on. Hayabusa loads no rules, stops with "No rules were loaded" and exits 1, so every host fails, as the startup notice says. They now say that.
- The README said to keep `lib` beside the two scripts. There are three: `Invoke-BulkHayabusa.ps1`, `Invoke-HayabusaRollup.ps1` and `Test-HayabusaCompatibility.ps1`.
- The USAGE step for adopting a new Hayabusa release named only the README's tested-version markers. It now names the ones in USAGE too.

## [0.8.0] - 2026-10-15

### Added

- A scheduled Hayabusa compatibility watcher. Once a week, and on demand, a workflow checks for a new Hayabusa release, runs `Test-HayabusaCompatibility.ps1` against it when it isn't the tested version, and files a `hayabusa-compat` issue with the result. It never changes the repo.

### Changed

- Tested against Hayabusa 4.2.0. The startup notice no longer fires on 4.2.0.
- The dashboard summary tiles show a plain count per severity, and now include an informational tile. The host subtext on the emergency, critical and high tiles is removed, so all six read the same way.
- Host names in the dashboard's host table, and the collections in the rules table's "Seen on" column, are shown as grey chips that wrap within the cell, so a long name no longer widens the table.
- The dashboard's host table heads its first column Hostname instead of Host. `triage_hosts.csv` keeps its Host column.
- The host table and `triage_hosts.csv` list hosts with results first, worst first, and hosts without results, such as Failed, Running and Pending, below them.

## [0.7.0] - 2026-10-14

### Added

- A compatibility self-test, `Test-HayabusaCompatibility.ps1`, that runs a Hayabusa binary against a generated sample and checks the flags, output columns and severity levels the tool relies on, plus a startup notice when the Hayabusa version differs from the tested one.

### Changed

- README trimmed to a scannable front page. The full reference moved to `docs/USAGE.md`.
- Dashboard section "Provenance" renamed to "Run details".
- The default severity floor is now medium instead of high.
- A run whose severity level resolves to emergency now warns at startup that no shipped Hayabusa rule is emergency, so without level-tuning no rules load and every host fails.

## [0.6.3] - 2026-10-13

### Added

- `-Help` and `-h` on both entry scripts. Prints a short usage summary and exits. PowerShell's `-?` and `Get-Help -Full` still work as before.

### Changed

- Expanded docs: worked example commands for customising a run, the output profile explained, and the ZIP limits spelled out.
- Sample output folder renamed from `Hayabusa` to `Output` so it isn't mistaken for the binary.

## [0.6.2] - 2026-10-13

### Fixed

- Rerun result attribution. A rerun no longer shows a previous run's detections or report as the new run's. A host that fails or produces nothing shows no stale counts.
- Atomic writes for the manifest, triage CSVs and dashboard, so an interrupted save can't wipe resume state on Windows PowerShell 5.1.
- A ZIP with an entry name Windows can't hold now fails only that collection instead of stopping the whole run on 5.1.
- Only a genuine path-length problem gets the shorter-OutputRoot advice. A non-ASCII disk-image path is refused with a message naming it.
- Per-host cleanup now runs even when a run is interrupted.
- A config with an empty severity level is refused at load.

## [0.6.1] - 2026-10-12

### Added

- First public release. Runs Hayabusa 4.1.0 across a folder of KAPE collections, one run per host, producing a per-host alert report, CSV timeline and log, plus a cross-host triage dashboard.
- Handles loose folders, ZIPs and VHD/VHDX disk images, extracting or mounting each as needed. Evidence is mounted read-only through a differencing child so the parent stays untouched, verified by hash before and after.
- ZIP handling hardened against path traversal, zip bombs and Windows long paths.
- Tested in CI on Windows PowerShell 5.1, PowerShell 7 on Windows, and PowerShell 7 on Linux.

[Unreleased]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.12.0...HEAD
[0.12.0]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.6.3...v0.7.0
[0.6.3]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/rorywag/Hayabusa-Bulk-Runner/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/rorywag/Hayabusa-Bulk-Runner/releases/tag/v0.6.1
