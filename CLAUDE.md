# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

As of the initial commit, this repository contains only a title-only `README.md`. No language, framework, build tooling, or tests have been chosen, so don't assume a stack from the project name; confirm it with the user before scaffolding.

Once code exists, replace this section with the actual build, lint, and test commands (including how to run a single test) and an overview of the architecture.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues for `ayaanmonappa/adaptive-ui`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
