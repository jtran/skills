---
name: jtran-rust-tdd
description: Test-driven development for Rust features and bug fixes. Use when the user requests TDD, red-green testing, test-first implementation, or a regression test that reproduces a bug before fixing it.
license: MIT
---

## Understand the change

If the codebase has a glossary (such as `GLOSSARY.md`), read it and use its terms in test names and interfaces. Read and follow the architecture decision records (ADRs) that apply to the change.

Choose one input and the outcome a caller should observe. For a bug, start with the smallest example that reproduces it. Clarify any ambiguity in the expected behavior before writing the test.

## Choose and confirm a test seam

A **seam** is a public interface where callers can trigger a behavior and observe the result. Read nearby tests and choose the narrowest seam that covers the whole behavior.

For example, calling `write_header` directly catches columns in the wrong order. It can't catch a CLI that ignores `--no-header`. Test that flag by running the command and checking stdout.

Before writing the first test at a seam, confirm the seam with the user unless they have already specified or approved it. Explain what it catches and what it misses. Reuse approved seams throughout the task.

Follow the crate's test conventions. Keep private helpers private.

## Work in vertical slices

A **vertical slice** delivers one observable behavior across the layers it needs. For a CSV exporter, parse `--no-header` and make the writer omit the header before starting `--delimiter`.

A **horizontal slice** covers one technical layer across several behaviors. For example, the parser recognizes both flags, but neither affects the CSV output yet. Writing tests for both flags before implementing either is also horizontal slicing.

Complete one red-green cycle before writing the next test. Use what the previous cycle revealed to choose the next behavior.

## Red-green testing

Write one failing test and verify that it fails for the expected reason. Make the smallest implementation change that passes it. Verify that it passes before choosing the next behavior.

Use `cargo nextest run` instead of `cargo test`.

## What good tests look like

Good tests read like an executable specification. Read the test names together. They should tell a caller what the code promises. Each test body should illustrate one promise with a concrete example.

Keep the setup small so the reader can see the starting conditions, the action, and the expected outcome. Assert a specific return value, error variant, or visible effect. Get the expected result from the requirements or a worked example.

Prefer real implementations over mocks. Tests should survive refactors that preserve observable behavior.

## Defer refactoring

Do not refactor as part of this skill. Save refactoring for a later review, preferably in a separate agent session.
