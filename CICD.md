# CI/CD

## Introduction
This documents the CI/CD operations setup for the `sale-check` project.

## Workflow Overview

The project uses GitHub Actions for CI/CD, with workflows defined in `.github/workflows/`:

- **npm-audit-on-pr.yml**: 
  - Runs `npm audit` to check for vulnerabilities on PRs to `main` and as a reusable workflow.
- **npm-test-on-pr.yml**: 
  - Runs tests using `npm test` (triggered after audit passes).
- **deploy-functions-on-merge.yml**: 
  - On merge to `main`, audits, tests, and deploys Firebase Functions. Sends email alerts if severe vulnerabilities are found.
- **deploy-hosting-on-merge.yml**: 
  - On merge to `main`, audits, tests, and deploys to Firebase Hosting.

## Workflow Sequence
```mermaid
flowchart TD
    PR[Pull Request to main] --> Audit[npm-audit-on-pr.yml]
    Audit -->|No critical/high| Test[npm-test-on-pr.yml]
    Audit -->|Critical/High| StopPR[Fail PR]
    pushMain[Merge to main] --> Functions[deploy-functions-on-merge.yml]
    pushMain --> Hosting[deploy-hosting-on-merge.yml]
    Functions --> F_Audit[npm-audit-on-pr.yml]
    F_Audit -->|No critical/high| F_Test[npm-test-on-pr.yml]
    F_Audit -->|Critical/High| Email[Send Alert Email]
    F_Test --> DeployFunctions[Deploy Firebase Functions]
    Hosting --> H_Audit[npm-audit-on-pr.yml]
    H_Audit -->|No critical/high| H_Test[npm-test-on-pr.yml]
    H_Test --> DeployHosting[Deploy Firebase Hosting]
```

1. **Pull Requests to `main`**:
   - `npm-audit-on-pr.yml` runs automatically to check for vulnerabilities.
   - If used as a reusable workflow, expects a `working-directory` input.

2. **Merges to `main`**:
   - `deploy-functions-on-merge.yml` and `deploy-hosting-on-merge.yml` are triggered.
   - Both run `npm audit` and `npm test` before deploying.
   - If vulnerabilities are found, an email alert is sent (functions deploy only).

3. **Deployment**:
   - Functions are deployed using the Firebase CLI.
   - Hosting is deployed using the Firebase GitHub Action.

## Secrets and Environment Variables

- Secrets like `GH_HTTPS_TOKEN`, `FIREBASE_API_KEY`, and service account keys are required for authentication and deployment.
- These are configured in the repository’s GitHub Secrets.

## Adding/Modifying Workflows

- Edit or add YAML files in `.github/workflows/`.
- Reference reusable workflows using the `uses:` keyword.

## References

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Firebase GitHub Actions](https://github.com/marketplace/actions/firebase-hosting-deploy)
