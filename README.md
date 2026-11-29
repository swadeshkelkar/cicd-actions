![Capstone Pipeline](https://github.com/swadeshkelkar/cicd-actions/actions/workflows/capstone-enchanced.yml/badge.svg?branch=main)

### This is a repo for CI-CD practice with GitHub Actions
Includes a small python calculator app and a pipeline that tests, builds docker images and releases

## Pipeline Flow
lint, test -> build -> smoke-test -> deploy-staging -> deploy-production (approval gate) -> production-rollback

## Security practices followed
- Only read permissions to all jobs
- Write permissions only to jobs which need it
- Full SHA references for actions instead of using just the version
- Approval gate for production environment
- Security audit via pip-audit for the required packages
- Protection for main branch and tag releases via rulesets
