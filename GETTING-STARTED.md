# Maintaining the Identity Recon IAM portfolio

This portfolio documents technical engineering outcomes from an authorized Microsoft Entra training tenant. Keep the reports factual and evidence-driven rather than reproducing course material.

## Documentation standard

1. Add **one technical report** per checkpoint under `reports/`.
2. Include objectives, environment, engineering implementation, observations, test results, risk, remediation and lessons learned.
3. Save only meaningful, sanitized screenshots under `evidence/checkpoint-XX/`.
4. Retain safe, reusable technical artifacts in `queries/` where appropriate.
5. Update the checkpoint progress table in the root `README.md`.
6. Do not maintain separate CISO or executive-report files.

## Current progress

Checkpoints **2–7** are documented. Checkpoint 8 (Zero Trust & Defense) is next. See the [technical reports](reports/) and the [governance evidence](evidence/checkpoint-07/).

Checkpoint 2 historically showed **122 sign-in** and **29 audit** events in its sampled 24-hour query window. Checkpoint 7 screenshots show that some configured governance workflows require follow-up validation. Neither observation is a claim of production security assurance.

## Before uploading

Restore the seven existing Checkpoint 2 screenshots using the helper script provided alongside this folder, or copy them from the original repository. Review all artifacts for tenant identifiers, tokens, secrets, and sensitive information.

If replacing an existing repository, delete obsolete CISO/executive reports from GitHub; uploading new files does **not** delete old ones.

## From a local Git checkout

```bash
git status
git add -A
git commit -m "docs: consolidate Identity Recon into technical reports through checkpoint 7"
git push origin main
```

Check `git status` before committing, particularly deletions, and confirm you are on the correct repository/branch.
