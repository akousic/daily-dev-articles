# Vercel CI tasks can now access AWS, Google Cloud, and Azure with OIDC

- **Source:** Vercel
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-21 21:59
- **Original:** https://vercel.com/changelog/vercel-ci-tasks-can-now-access-aws-google-cloud-and-azure-with-oidc

## Summary

Vercel CI tasks can now access AWS, Google Cloud, and Azure with short-lived OIDC tokens, so you no longer have to store cloud access keys as CI secrets. Tag a task with ci:oidc:aws, ci:oidc:gcp, or ci:oidc:azure. Before the task runs, Vercel CI exchanges its token for that cloud and writes credentials where the cloud's SDKs and CLIs already look: an AWS profile, Google Application Default Credentials, or an Azure federated token file.

## Key Takeaways

- // apps/web/turbo.json{ "extends": ["//"], "tasks": { "upload": { "tags": ["ci", "ci:oidc:aws"] } }} Each token lasts one hour and identifies your team, repository, branch, and task, so your cloud's trust settings decide which runs get access.
- For other services that accept OIDC, such as HashiCorp Vault or a package registry, tag the task ci:oidc:token and exchange VERCEL_OIDC_TOKEN for the audience you need.
- Read the documentation to connect your cloud provider.

---
_Auto-generated daily digest entry._
