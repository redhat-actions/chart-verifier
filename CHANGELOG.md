# chart-verifier CHANGELOG

## v2.0.2

### CI & Infrastructure
- Add workflow to rebuild bundle on Dependabot PRs. [#27](https://github.com/redhat-actions/chart-verifier/pull/27)
- Add workflow to auto-approve and auto-merge Dependabot PRs. [#38](https://github.com/redhat-actions/chart-verifier/pull/38)
- Change Dependabot schedule from weekly to monthly.

### Dependency Updates
- Bump `cross-spawn` from 7.0.6 to 7.1.2. [#46](https://github.com/redhat-actions/chart-verifier/pull/46)
- Bump `undici` from 6.27.0 to 6.29.1. [#29](https://github.com/redhat-actions/chart-verifier/pull/29), [#37](https://github.com/redhat-actions/chart-verifier/pull/37), [#43](https://github.com/redhat-actions/chart-verifier/pull/43)
- Bump `postcss` from 8.5.22 to 8.5.25. [#28](https://github.com/redhat-actions/chart-verifier/pull/28)
- Bump `brace-expansion` from 5.0.8 to 5.0.12. [#39](https://github.com/redhat-actions/chart-verifier/pull/39)
- Bump `vite` from 8.3.1 to 8.3.4. [#41](https://github.com/redhat-actions/chart-verifier/pull/41)
- Bump `@vitest/mocker` and `vitest`. [#42](https://github.com/redhat-actions/chart-verifier/pull/42)
- Bump `redhat-actions/openshift-tools-installer` from 2 to 3. [#30](https://github.com/redhat-actions/chart-verifier/pull/30)
- Bump the dev-deps group with 4 updates. [#32](https://github.com/redhat-actions/chart-verifier/pull/32), [#40](https://github.com/redhat-actions/chart-verifier/pull/40), [#45](https://github.com/redhat-actions/chart-verifier/pull/45)
- Bump the dev-deps group with 3 updates. [#34](https://github.com/redhat-actions/chart-verifier/pull/34), [#44](https://github.com/redhat-actions/chart-verifier/pull/44)
- Bump the dev-deps group with 5 updates. [#35](https://github.com/redhat-actions/chart-verifier/pull/35)
- Bump the dev-deps group with 2 updates. [#33](https://github.com/redhat-actions/chart-verifier/pull/33), [#36](https://github.com/redhat-actions/chart-verifier/pull/36)

## v2.0.1
- Bump `redhat-actions/oc-login` from v1 to v2 in verify workflow
- Bump dev dependencies (`eslint`, `@types/node`)
- Update CODEOWNERS to use `@redhat-actions/maintainers`
- Remove repo-level SECURITY.md in favor of org-wide default

## v2.0.0
- **Breaking**: Upgrade action runtime from Node 20 to Node 24
- Upgrade `@actions/core` from v1 to v3 and `@actions/exec` from v1 to v3
- Upgrade TypeScript from v5.4 to v6, ESLint from v8 to v10 (flat config)
- Upgrade `@vercel/ncc` from v0.38 to v0.44
- Upgrade all CI workflow actions (`checkout@v7`, `setup-node@v7`, runners to `ubuntu-24.04`)
- Remove unused dependencies (`zlib`, `@actions/github`, `@actions/io`, `@types/sarif`)
- Remove deprecated CRDA security scan workflow
- Fix verify workflow: install `oc` CLI before `oc-login` step
- Add `permissions`, concurrency groups, and path filters to CI workflows
- Add Dependabot configuration, CODEOWNERS, and SECURITY.md
- Enable secret scanning and push protection
- Resolve all npm audit vulnerabilities (22 → 0)

## v1.3
- Update action to run on Node20. https://github.blog/changelog/2023-09-22-github-actions-transitioning-from-node-16-to-node-20/

## v1.2
- Update action to run on Node16. https://github.blog/changelog/2022-05-20-actions-can-now-run-in-a-node-js-16-runtime/

## v1.1
- Make input KUBECONFIG optional

## v1.0.1
- Fix input `verify_args` split issue

## v1
- Initial Release
