# Laravel Security CI | GitHub Free public demonstration

This repository is a **small PHP/Composer acceptance-test fixture**, not a fully installed Laravel application.
It demonstrates the same Composer Audit, Gitleaks and Semgrep security gate that can be
applied to a **real Laravel project with a genuine composer.lock**.

1. Replace `wenweii` in `.github/workflows/security-ci.yml`.
2. Open a clean PR against `main`, and wait for CI to finish.
3. Only after the first successful CI, add `security-gate` as a required check
   under Settings > Branches > Add classic branch protection rule.
4. Follow the accompanying Traditional Chinese beginner's manual for TC-01...TC-07.

Do not publish real company code, credentials, or logs in this public demonstration.

## Security CI P0 · 2026-12-22

Caller workflow 涵蓋對 main 的 PR、main push、手動及每日 21:23 UTC（台北次日 05:23）完整掃描。新版驗收時，將 Caller 引用改為核准發布的中央 commit SHA，並在 Actions Summary 確認中央和 Caller 兩個 SHA。完整報告位於執行紀錄的 `security-ci-report` Artifact。
