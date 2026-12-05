# Fork workflow

This fork of nanovms/lwip ships the lwIP that barnamumtyan/nanos vendors.
Branches: `master` = released (nanovms STABLE-2_1_x + fork fixes), `dev` =
master + fixes being tried, fix branches cut from `master`. Releases are
tags `ospatarul.<n>` (earlier: `ship2-2026-12-04`, `ship2-2026-12-05`);
nanos pins one by tag in its Makefile.

The full workflow, nanos and lwIP together, is FORK-WORKFLOW.md in
barnamumtyan/nanos.
