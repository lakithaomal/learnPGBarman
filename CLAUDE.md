# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Python-based learning repository for [pgBarman](https://pgbarman.org/) — a backup and recovery manager for PostgreSQL. The project is in early/empty state; no source files, tests, or tooling have been committed yet.

## Stack

- Language: Python (inferred from `.gitignore` which includes Python, pytest, ruff, and uv/poetry/pdm patterns)
- Database: PostgreSQL with Barman for backup/recovery

## Development Setup

No build system or dependency file exists yet. Once added, update this file with:
- How to install dependencies (e.g., `uv sync`, `pip install -r requirements.txt`)
- How to run tests (e.g., `pytest`, `pytest tests/test_foo.py::test_bar`)
- How to lint (e.g., `ruff check .`, `ruff format .`)
