# World-App CI provider policy — CircleCI only

**Owner decision recorded 2026-11-22:** GitHub Actions execution is unavailable owing to exceeded usage limits and a billing restriction on the account. Use **CircleCI** for automated checks and any future packaging/release actions. GitHub remains the source repository.

This repository currently has only minimal project documentation, not a testable application. Its initial CircleCI job checks basic repository and policy integrity **only**; it does not prove an app build or successful release.

The existing `.github/workflows/latest-release-homepage.yml` is a legacy GitHub Actions workflow and **must not be relied on**. Its release automation needs an independently verified CircleCI equivalent, with explicit authorization before publishing. Never silently re-enable GitHub Actions or increase billing.

Primary controller: https://github.com/sudipdasin/CI-Master-Control
Canonical policy: https://github.com/sudipdasin/CI-Master-Control/blob/main/docs/STANDING_CI_PROVIDER_POLICY.md

CircleCI config presence is not proof of project enrollment or a green pipeline. Confirm actual project setup, exact-SHA job status and logs.
