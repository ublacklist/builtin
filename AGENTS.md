# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

This repository hosts the built-in SERPINFO files (`serpinfo/*.yml`) of the [uBlacklist](https://github.com/iorate/ublacklist) browser extension, which downloads them periodically. The SERPINFO specification is available as the agent skill `ublacklist-serpinfo`, published in [ublacklist/packages](https://github.com/ublacklist/packages).

## Verifying Changes

After editing, run `pnpm check`.

## Rules

- Do not edit the instance list in `serpinfo/searxng.yml` by hand. CI regenerates it from searxng/searx-instances.
