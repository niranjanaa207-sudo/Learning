# SARs Module - Playwright Python Project

This project is a Playwright-based test automation suite for the SARs Module.

## Prerequisites

- Python 3.8+
- Playwright

## Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   playwright install
   ```

## Running Tests

To run the tests:
```bash
pytest
```

To run tests in headed mode:
```bash
pytest --headed
```
