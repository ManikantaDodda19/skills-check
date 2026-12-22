# Contributing to Skills Check

Thank you for considering a contribution.

## Before you start

- Check the existing issues and pull requests to avoid duplicating work.
- For a significant feature or behavior change, open an issue first to discuss the approach.
- Keep changes focused and explain the problem they solve.

## Local development

1. Fork the repository and clone your fork:

   ```bash
   git clone https://github.com/<your-github-username>/skills-check.git
   cd skills-check
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install development dependencies:

   ```bash
   python -m pip install -r requirements-dev.txt
   ```

4. Run the test suite before submitting:

   ```bash
   python -m pytest -v
   ```

## Pull request checklist

- [ ] The change has a clear description and scope.
- [ ] Tests were added or updated when appropriate.
- [ ] The full test suite passes locally.
- [ ] Documentation was updated when behavior or setup instructions changed.
- [ ] No API keys, passwords, personal resumes, database files, or other private data are included.
- [ ] Changes do not claim that ATS estimates guarantee results with commercial ATS products.

## Security and private data

Never commit a real `.env` file, API credentials, database connection strings, uploaded resumes, or personal information. Use `.env.example` for documenting variable names and safe example values.

For security vulnerabilities, follow [SECURITY.md](SECURITY.md) rather than opening a public issue.
