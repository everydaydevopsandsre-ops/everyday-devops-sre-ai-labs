# Lab 01: Automated PR Diff Gatekeeper with GitHub Actions

## Architecture Flow
```mermaid
flowchart LR
    A[Developer Opens PR] --> B[GitHub Actions Runner]
    B --> C[git diff origin/main...HEAD]
    C --> D{Risky Pattern?}
    D -- Yes (:latest / root) --> E[Fail Check & Block Merge]
    D -- No --> F[Green Checkmark]
```

## Key Commands Used
```bash
# View only changed lines between main and your feature branch
git diff origin/main...HEAD -- ':(exclude).env'

# Create a test branch for your PR
git checkout -b fix/dockerfile-test
```

## Production SRE Guardrail
Always exclude `.env` and secret files inside `git diff` (`:(exclude).env`) so sensitive credentials never enter CI logs.
