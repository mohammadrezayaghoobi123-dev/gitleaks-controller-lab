# B2 Controller Workflow Dispatch — Evidence Record

**Date:** 2026-12-08  
**Repository:** `mohammadrezayaghoobi123-dev/gitleaks-controller-lab`  
**Scope:** Isolated public lab only; no source Chat-gpt repository changes.

## 1. Baseline

- Lab default branch: `main`
- Lab main SHA before evidence recording: `1dc9cb267cd05b16864058c14e1c3f159e6ba65b`
- Only collaborator observed: `mohammadrezayaghoobi123-dev` (admin)
- Branch protection: administrator enforcement, linear history, conversation resolution, force-push/deletion disabled.
- Actions policy: enabled; selected actions limited to GitHub-owned actions; SHA pinning required; default workflow token permissions read-only.
- No App key, PAT, repository secret, OIDC token, or third-party Action is used in this experiment.

## 2. Workflow contract

- `.github/workflows/controller-dispatch-probe.yml`: parent workflow, manually dispatched, job permission `actions: write` only.
- `.github/workflows/controller-child-probe.yml`: child workflow, manually dispatched, permission `{}`.
- Parent generates a random 32-hex correlation ID, reads the current `main` SHA, dispatches the child with `ref=main`, then reconciles exactly one child run by correlation ID and validates its branch, SHA, and terminal conclusion.
- No checkout, PR code execution, external Action, App credential, secret or OIDC is used.

## 3. First attempt and correction

- Parent run `48039237085` failed because the test expected HTTP 204 while GitHub returned HTTP 200.
- This was a test assertion error, not a dispatch-permission failure.
- Child run `48039260414` was nevertheless created and completed successfully on the expected lab main SHA `7bfca88c5ed8cd0b764cdae00afdc1c003eae9b0`.
- PR #2 changed the allowed successful HTTP response set to `200/201/202/204`, retaining all identity and cardinality assertions.

## 4. Successful exact run

- Parent run: `48039587144`
- Parent status/conclusion: `completed / success`
- Parent event/ref: `workflow_dispatch / main`
- Parent head SHA: `1dc9cb267cd05b16864058c14e1c3f159e6ba65b`
- Child run: `48039607295`
- Child status/conclusion: `completed / success`
- Child event/ref: `workflow_dispatch / main`
- Child head SHA: `1dc9cb267cd05b16864058c14e1c3f159e6ba65b`
- Correlation ID: `d5ac57bd29b34dbe8242bcdc5cddc0e1`
- HTTP response observed from dispatch endpoint: `200`
- Parent reconciliation found exactly one matching child run and validated exact head SHA and success conclusion.

## 5. Conclusion

**PASS for the narrow proposition tested:** a workflow running in the lab Controller repository with only `GITHUB_TOKEN` permission `actions: write` can start a `workflow_dispatch` child on the explicit default-branch ref, and can reconcile exactly one child run on the expected SHA.

This does not prove:
- GitHub App Check creation or expected-source binding.
- Publisher result authenticity or resistance to a compromised scanner.
- Fork-head Check association.
- End-to-end B2 architecture readiness.

## 6. Next gated experiment

The next experiment is GitHub App registration/install on the lab repository with only `Checks: write` and `Commit statuses: write`, followed by App-owned Check creation and expected-source read-back. The App must be installed only on this lab repository. No permission or credential is to be granted to the source Chat-gpt repository.
