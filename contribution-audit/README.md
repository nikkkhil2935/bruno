# Contribution regression audit

This fork-only workflow runs targeted tests against the exact reviewed heads of 12 upstream pull requests. It is independent of upstream workflow approval and does not modify any PR branch. It is not a substitute for the full upstream CI matrix or maintainer review.

- [PR #10144](https://github.com/usebruno/bruno/pull/10144): `c1a1d32f237b98acad670902ebc9de94b8ac35d2` — parse-env-override.spec.js cli-global-env-var-override.spec.js
- [PR #10142](https://github.com/usebruno/bruno/pull/10142): `2556cb22d28937219fbca8b3014963fbce669d1e` — reporter-paths.spec.js run-reporter-path-conflict.spec.js
- [PR #10140](https://github.com/usebruno/bruno/pull/10140): `2db2716fb2da7ad26c4b35c1ab750f7a74101e94` — collection-tree-index.spec.js run-folder-tags.spec.js
- [PR #10138](https://github.com/usebruno/bruno/pull/10138): `591ec66601b7c4662500250a162887cb6811d2c9` — e2e/tests/shortcuts/search-actions.spec.ts
- [PR #10137](https://github.com/usebruno/bruno/pull/10137): `26a42ea092d7d6382e71cdf939fa9e1e17f8d7ec` — template.spec.ts
- [PR #10136](https://github.com/usebruno/bruno/pull/10136): `a17fdc79340e8bdeedb7b5223f63cf5648089631` — failures-only.spec.js run-failures-only.spec.js
- [PR #10135](https://github.com/usebruno/bruno/pull/10135): `f55d09f771a8572061de83c6f739cbe06e520a47` — openapi-scalar-json-bodies.spec.js
- [PR #10133](https://github.com/usebruno/bruno/pull/10133): `3def90991a0d25c0f94a41b7a3d382ebdc0fdf6b` — filter-requests-with-tests.spec.js run-tests-only-inheritance.spec.js
- [PR #10131](https://github.com/usebruno/bruno/pull/10131): `fe80e3ac3071910b723b9fceb4cbbf90e0742d5a` — run-response-json-parsing.spec.js
- [PR #10129](https://github.com/usebruno/bruno/pull/10129): `3e1a55a94aefca96c37b0078f681648ebb51d44e` — run-reporter-write-errors.spec.js
- [PR #10127](https://github.com/usebruno/bruno/pull/10127): `f2e0f3594ee9ab6c945edc3236304f830185958e` — junit.spec.js
- [PR #10126](https://github.com/usebruno/bruno/pull/10126): `85451b3466c4172c50d727574c79eaa01a1fc693` — ws-client.spec.js
