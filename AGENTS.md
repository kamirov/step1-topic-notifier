# Common procedures

- Apply the grill-me skill (`house-rules:grill-me`) to all prompts. Skip it for automated events and for review agents, since nobody is there to answer.
- After opening a pull request or pushing commits to one, follow the pr-review skill (`house-rules:pr-review`): wait for Codex to try to review; if it hits its usage limits, errors, or posts nothing within 20 minutes, launch a separate Claude agent with fresh context to review the PR, and wait for it to finish. Don't hand off or merge before the latest commit has been reviewed.
