# Security Policy

## Reporting a vulnerability

Please do not publish exploitable security details in a public issue or pull request.

Use GitHub's **Private vulnerability reporting** option in the repository's Security tab when it is available. If private reporting is not enabled, contact the repository owner privately through their GitHub profile and include:

- A concise description of the issue.
- The affected file, endpoint, or component.
- Steps to reproduce the issue, using test data only.
- The potential impact and any suggested mitigation.

Do not include real resumes, personal data, passwords, API keys, or production database credentials in a report.

## Security considerations for contributors

- Keep secrets in environment variables; never commit them.
- Use synthetic resumes and test accounts in development and tests.
- Preserve upload validation and authorization checks when changing backend routes.
- Do not expose internal exception details, credentials, or session tokens in API responses or logs.
- Review dependency update pull requests before merging.
