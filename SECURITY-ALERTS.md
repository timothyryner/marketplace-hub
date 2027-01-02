# Security Alerts: marketplace-hub

This file is maintained automatically by SecurityBot. Each entry is a published vulnerability that affects a dependency version this repo actually resolves. Sources: GitHub Advisory Database and PyPA via OSV.dev, severities from GitHub advisories, cross-checked against the CISA Known Exploited Vulnerabilities list.

**For coding agents:** apply the patch step for each Open entry, run the tests, and commit the lockfile change. Don't edit this file by hand; SecurityBot marks entries Resolved once the repo no longer resolves an affected version.

Last scan: 2026-12-30 (CST). Full scan: every lockfile and pinned Python requirement (including resolved transitive Python packages) checked against OSV.dev, the GitHub Advisory Database, NVD and the CISA KEV catalog (1810 entries).

Open alerts: High 1, Moderate 3, Low 1. On CISA known-exploited list: 0.

## Quick fix summary

Lowest version that clears every open advisory for each installed package (upgrading to this or later fixes them all).

| Package | Installed | Upgrade to at least | File |
|---|---|---|---|
| semver (npm) | 6.3.1, 7.7.4, 7.8.5 | 6.3.2 (6.x copies) / 7.8.6 (7.x copies) | `package-lock.json` |
| minimatch (npm) | 11.0.10 | 11.0.33 | `package-lock.json` |
| ws (npm) | 8.23.1 | 8.23.4 | `package-lock.json` |

## Open alerts

### GHSA-rfgr-cjwv-66j6: semver (Moderate)
<!-- securitybot-id: GHSA-rfgr-cjwv-66j6|npm|semver -->
- Status: Open
- Advisory: [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)
- CVE: CVE-2026-137201
- Severity: Moderate
- CISA known-exploited: No
- Summary: node-semver has Regular Expression Denial of Service (ReDoS) in range parsing
- Package: `semver` (npm), transitive dependency
- Affected versions: < 5.7.3; >= 6.0.0, < 6.3.2; >= 7.0.0, < 7.8.6
- Installed 6.3.1 at `node_modules/semver` (dev); 7.7.4 at `node_modules/@typescript-eslint/typescript-estree/node_modules/semver` and `node_modules/is-bun-module/node_modules/semver` (dev); 7.8.5 at `node_modules/sharp/node_modules/semver`. Fixed in 5.7.3 / 6.3.2 / 7.8.6. Patch: add npm overrides in `package.json`: `"semver@6": "^6.3.2", "semver@7": "^7.8.6"` (merge into any existing `overrides`; keep any existing nested semver overrides), then run `npm install` and confirm with `npm ls semver` that every 6.x copy is >= 6.3.2 and every 7.x copy is >= 7.8.6. Then run the tests and build.

### minimatch (Moderate): 5 advisories
<!-- securitybot-id: GHSA-p9q2-3w37-w9wr|npm|minimatch -->
<!-- securitybot-id: GHSA-69rp-mmxg-f33g|npm|minimatch -->
<!-- securitybot-id: GHSA-x3pc-7mcg-p4r2|npm|minimatch -->
<!-- securitybot-id: GHSA-49wm-jrhm-7jr8|npm|minimatch -->
<!-- securitybot-id: GHSA-2mvf-44v5-7m6v|npm|minimatch -->
- Status: Open
- Advisories (none withdrawn, none on the CISA KEV list):
  - [GHSA-p9q2-3w37-w9wr](https://github.com/isaacs/minimatch/security/advisories/GHSA-p9q2-3w37-w9wr) CVE-2026-162207 (Moderate, CVSS 3.1 5.9): minimatch: superlinear compile-time CPU denial of service in `Minimatch.mergeRows()` when compiling a crafted untrusted glob pattern under default options, which can block the Node.js event loop. Affected `>= 11.0.0, < 11.0.25`. Fixed in 11.0.25.
  - [GHSA-69rp-mmxg-f33g](https://github.com/isaacs/minimatch/security/advisories/GHSA-69rp-mmxg-f33g) CVE-2026-162208 (Moderate, CVSS 3.1 5.9): DFA cache eviction bypass causes excessive memory retention in minimatch with fixed patterns. Affected `>= 11.0.0, <= 11.0.22`. Fixed in 11.0.23. Installed affected copy: minimatch 11.0.10 (`package-lock.json`: `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` (dev-only)).
  - [GHSA-x3pc-7mcg-p4r2](https://github.com/isaacs/minimatch/security/advisories/GHSA-x3pc-7mcg-p4r2) CVE-2026-162209 (Moderate, CVSS 3.1 5.9): minimatch cache weight ignores optimizationLevel:2 row expansion, retaining about 50 MB per 144-byte pattern and exhausting the Node.js heap. Affected `>= 11.0.8, < 11.0.14`. Fixed in 11.0.14. Installed affected copy: minimatch 11.0.10 (`package-lock.json`: `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` (dev-only)).
  - [GHSA-49wm-jrhm-7jr8](https://github.com/isaacs/minimatch/security/advisories/GHSA-49wm-jrhm-7jr8) CVE-2026-162211 (Low, CVSS 3.1 3.7): Cache poisoning via `optionsKey()`: `JSON.stringify` maps `null`, `NaN`, and `±Infinity` to the same key for `maxGlobstarRecursion` and `braceExpandMax`. Affected `>= 11.0.3, <= 11.0.11`. Fixed in 11.0.12. Installed affected copy: minimatch 11.0.10 (`package-lock.json`: `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` (dev-only)).
  - [GHSA-2mvf-44v5-7m6v](https://github.com/isaacs/minimatch/security/advisories/GHSA-2mvf-44v5-7m6v) CVE-2026-162249 (Low, CVSS 3.1 3.7): Cache poisoning through `defaults()`: `optionsKey()`'s JSON key omits inherited options that `copyOptions()` passes to the matcher (a residual of GHSA-3924-r96c-gp9w). Affected `>= 11.0.6, <= 11.0.10`. Fixed in 11.0.11. Installed affected copy: minimatch 11.0.10 (`package-lock.json`: `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` (dev-only)).
- Severity: Moderate (CVSS 3.1: 5.9)
- CISA known-exploited: No
- Package: `minimatch` (npm), transitive dev dependency
- Affected versions: >= 11.0.0, < 11.0.25
- Installed 11.0.10 at `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` in `package-lock.json` (dev-only, via `@typescript-eslint/typescript-estree`). The minimatch 3.1.5 copy at `node_modules/minimatch` in `package-lock.json` (dev-only) is outside this range. Fixed in 11.0.25. Patch: in the existing `overrides` object in `package.json`, change the `minimatch` value under `"@typescript-eslint/typescript-estree"` from `"^11.0.8"` to `"^11.0.25"`. Do not add a top-level `minimatch` override that would also rewrite the unaffected 3.1.5 copy. Run `npm install` and confirm with `npm ls minimatch` that every 11.x copy is 11.0.25 or later and the 3.1.5 copy is unchanged. Then run `npm run lint` and `npm run build`. Also verify GHSA-69rp-mmxg-f33g / CVE-2026-162208 for the related package `@isaacs/nonrecursive-glob-match`: installed 1.1.0 at `node_modules/@isaacs/nonrecursive-glob-match` in `package-lock.json` (dev-only). That package is affected at `>= 1.0.1, <= 1.1.10` and fixed in 1.1.11. minimatch 11.0.25 requires `@isaacs/nonrecursive-glob-match` `^1.1.13`. After upgrading, run `npm ls @isaacs/nonrecursive-glob-match`; if any copy is still affected, merge an override `"@isaacs/nonrecursive-glob-match": "^1.1.11"` into the existing `overrides` in that directory's `package.json`, run `npm install` again, and rerun the checks. Lowest minimatch version that fixes all 5 advisories in this entry: 11.0.25.

### ws (High): 4 advisories
<!-- securitybot-id: GHSA-w7p6-25gg-jppr|npm|ws -->
<!-- securitybot-id: GHSA-rx28-c24h-x234|npm|ws -->
<!-- securitybot-id: GHSA-8862-65x6-997w|npm|ws -->
<!-- securitybot-id: GHSA-25qv-j4h4-x525|npm|ws -->
- Status: Open
- Advisories (GHSA-w7p6-25gg-jppr and GHSA-rx28-c24h-x234 published 2026-12-30; GHSA-8862-65x6-997w and GHSA-25qv-j4h4-x525 published on the ws maintainer advisory page 2026-12-18 and in NVD 2026-12-29; none withdrawn, none on the CISA KEV list):
  - [GHSA-w7p6-25gg-jppr](https://github.com/advisories/GHSA-w7p6-25gg-jppr) CVE-2026-162252 (High, CVSS 3.1 7.5): ws: DoS via uncaught TypeError when parsing WebSocket frames. A peer can crash the process with properly timed frames. Affected `>= 8.0.0, < 8.23.2` (fixed in 8.23.2) and `>= 7.0.0, < 7.5.15` (fixed in 7.5.15); also `>= 6.0.0, < 6.2.8` and `>= 5.0.0, < 5.2.9`.
  - [GHSA-rx28-c24h-x234](https://github.com/advisories/GHSA-rx28-c24h-x234) CVE-2026-162253 (High, CVSS 3.1 7.5): ws: Memory exhaustion DoS via retained backing buffers. A peer can send an incomplete fragmented message that makes the other peer retain large backing buffers until memory is exhausted. Affected `>= 8.0.0, < 8.23.2` (fixed in 8.23.2) and `>= 7.0.0, < 7.5.15` (fixed in 7.5.15); also `< 5.2.9` and `>= 6.0.0, < 6.2.8`.
  - [GHSA-8862-65x6-997w](https://github.com/websockets/ws/security/advisories/GHSA-8862-65x6-997w) CVE-2026-162250 (High, CVSS 3.1 7.5): ws: DoS via unaborted decompression after payload limit exceeded. When `permessage-deflate` is enabled, decompression can continue after the payload limit is exceeded, exhausting CPU and starving other connections. Affected `>= 8.0.0, < 8.23.4` (fixed in 8.23.4) and `>= 7.0.0, < 7.5.16` (fixed in 7.5.16); also `>= 2.0.0, < 5.2.10` (fixed in 5.2.10) and `>= 6.0.0, < 6.2.9` (fixed in 6.2.9).
  - [GHSA-25qv-j4h4-x525](https://github.com/websockets/ws/security/advisories/GHSA-25qv-j4h4-x525) CVE-2026-162251 (High, CVSS 3.1 7.5): ws: DoS via event loop blocking when parsing WebSocket frames. Processing many tiny buffered chunks takes quadratic time and can block the receiving peer's event loop. Affected `>= 8.0.0, < 8.23.4` (fixed in 8.23.4) and `>= 7.0.0, < 7.5.16` (fixed in 7.5.16); also `>= 2.0.0, < 5.2.10` (fixed in 5.2.10) and `>= 6.0.0, < 6.2.9` (fixed in 6.2.9).
- Severity: High (CVSS 3.1: 7.5)
- CISA known-exploited: No
- Package: `ws` (npm), transitive dependency
- Affected versions: >= 8.0.0, < 8.23.4
- Installed: 8.23.1 at `node_modules/ws` in `package-lock.json` (not dev-only, via `@supabase/realtime-js`, which depends on `ws ^8.18.2`). Lowest version that fixes all four advisories: 8.23.4. Patch: in `package.json`, change the existing top-level override `"ws": "^8.23.0"` to `"ws": "^8.23.4"` (keep all other overrides). Every ws copy in this repo is 8.x, so a single 8.x override is safe. Run `npm install` and confirm with `npm ls ws` that every ws copy is 8.23.4 or later. Then run the tests and build.
- Tracking issue: [#30](https://github.com/timothyryner/marketplace-hub/issues/30)
- Open pull request: [#31](https://github.com/timothyryner/marketplace-hub/pull/31) upgrades ws to 8.23.4.


### minimatch: newer vendor advisories
<!-- securitybot-id: GHSA-j45f-28x4-x885|npm|minimatch -->
<!-- securitybot-id: GHSA-58cg-cf7x-xrp8|npm|minimatch -->
- Status: Open
- Advisories: published on isaacs/minimatch, not yet in the global GitHub Advisory Database or OSV. None on the CISA KEV list.
  - [GHSA-j45f-28x4-x885](https://github.com/isaacs/minimatch/security/advisories/GHSA-j45f-28x4-x885) (Low, published 2026-12-29): quadratic pattern-compile time in minimatch 11.x. Affected >= 11.0.0, <= 11.0.30. Fixed in 11.0.31.
  - [GHSA-58cg-cf7x-xrp8](https://github.com/isaacs/minimatch/security/advisories/GHSA-58cg-cf7x-xrp8) (Moderate, published 2026-12-31): magic pattern plus unclosed [ remains quadratic. Affected >= 11.0.0, <= 11.0.31. Fixed in 11.0.33.
- Severity: Moderate
- CISA known-exploited: No
- Installed minimatch 11.0.10 under @typescript-eslint/typescript-estree. Patch: in package.json, change the existing nested override so that copy resolves to 11.0.33 or later, keeping all other overrides. Do not add a top-level minimatch override that rewrites the unaffected 3.1.5 copy. Run npm install and confirm with npm ls minimatch that every 11.x copy is 11.0.33 or later and the 3.1.5 copy is unchanged. Then run the tests and build.

## Resolved

### GHSA-2xrw-5p2q-h55j: js-yaml (High)
<!-- securitybot-id: GHSA-2xrw-5p2q-h55j|npm|js-yaml -->
- Status: Resolved (verified 2026-12-29 CST: the default branch now resolves js-yaml 4.3.3; fixed in [PR #29](https://github.com/timothyryner/marketplace-hub/pull/29), merge commit 0eb31775a5cf7fe4e997ebeb0936da943be35a61)
- Advisory: [GHSA-2xrw-5p2q-h55j](https://github.com/nodeca/js-yaml/security/advisories/GHSA-2xrw-5p2q-h55j) (upstream maintainer advisory)
- CVE: CVE-2026-162278
- Severity: High (CVSS 3.1: 7.5)
- CISA known-exploited: No
- Summary: js-yaml: Uncontrolled Resource Consumption
- Package: `js-yaml` (npm), transitive dev dependency
- Affected versions: >= 4.0.0, < 4.3.3
- Installed 4.3.2 at `node_modules/js-yaml` in `package-lock.json` (dev-only, via `@eslint/eslintrc` 3.3.5, which depends on `js-yaml ^4.1.1`). Fixed in 4.3.3. Patch: in `package.json`, merge `"js-yaml": "^4.3.3"` into the existing `overrides` object, keeping all other overrides. Run `npm install` in the repo root and confirm with `npm ls js-yaml` that every copy is 4.3.3 or later (use the 4.x release line; npm's `latest` tag is js-yaml 5.x). Commit `package.json` and `package-lock.json`, then run `npm run lint` and `npm run build` in the repo root.

### GHSA-4f2j-f7g9-g3gf: next (High)
<!-- securitybot-id: GHSA-4f2j-f7g9-g3gf|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-4f2j-f7g9-g3gf](https://github.com/vercel/next.js/security/advisories/GHSA-4f2j-f7g9-g3gf) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154798
- Severity: High
- CISA known-exploited: No
- Summary: Platform credential disclosure via Server Action redirect chains in Next.js App Router
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 13.0.0, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-rq6j-fh97-5944: next (High)
<!-- securitybot-id: GHSA-rq6j-fh97-5944|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-rq6j-fh97-5944](https://github.com/vercel/next.js/security/advisories/GHSA-rq6j-fh97-5944) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154808
- Severity: High
- CISA known-exploited: No
- Summary: Unsafe `distDir` exposes private build artifacts and Server Action encryption keys (requires an operator-configured build-output directory that overlaps a served static root; default `.next` is not affected)
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 15.0.0, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-88fg-wmqf-r2vf: next (High)
<!-- securitybot-id: GHSA-88fg-wmqf-r2vf|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-88fg-wmqf-r2vf](https://github.com/vercel/next.js/security/advisories/GHSA-88fg-wmqf-r2vf) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154801
- Severity: High
- CISA known-exploited: No
- Summary: Unauthenticated denial of service in Next.js automatic HEAD handling of streaming Route Handlers
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 15.5.0, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-8887-pcm3-cj28: next (High)
<!-- securitybot-id: GHSA-8887-pcm3-cj28|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-8887-pcm3-cj28](https://github.com/vercel/next.js/security/advisories/GHSA-8887-pcm3-cj28) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154800
- Severity: High
- CISA known-exploited: No
- Summary: Denial of service in Next.js Image Optimization via crafted TIFF image
- Package: `next` (npm), direct dependency
- Affected versions: next >= 15.5.0, <= 15.5.29; next >= 16.0.0, <= 16.5.1
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-7v27-pfr2-q832: next (High)
<!-- securitybot-id: GHSA-7v27-pfr2-q832|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-7v27-pfr2-q832](https://github.com/vercel/next.js/security/advisories/GHSA-7v27-pfr2-q832) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154799
- Severity: High
- CISA known-exploited: No
- Summary: Denial of service in self-hosted Next.js Image Optimization via extreme-aspect-ratio PNG images
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 15.5.0, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-v7pf-f7p7-pj9g: next (Moderate)
<!-- securitybot-id: GHSA-v7pf-f7p7-pj9g|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-v7pf-f7p7-pj9g](https://github.com/vercel/next.js/security/advisories/GHSA-v7pf-f7p7-pj9g) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154810
- Severity: Moderate
- CISA known-exploited: No
- Summary: Cross-site scripting via cross-origin link prefetch in Next.js App Router
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 15.2.1, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-v3w4-h9c5-whmh: next (Moderate)
<!-- securitybot-id: GHSA-v3w4-h9c5-whmh|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-v3w4-h9c5-whmh](https://github.com/vercel/next.js/security/advisories/GHSA-v3w4-h9c5-whmh) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154809
- Severity: Moderate
- CISA known-exploited: No
- Summary: Authorization bypass in Next.js middleware (proxy) via duplicate query parameters (Next.js now states Proxy is not an authorization boundary)
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 15.5.0, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-ccxq-p9j9-rxm5: next (Moderate)
<!-- securitybot-id: GHSA-ccxq-p9j9-rxm5|npm|next -->
- Status: Resolved (verified 2026-12-24 CST: the default branch no longer resolves an affected version; now resolves next 16.5.3)
- Advisory: [GHSA-ccxq-p9j9-rxm5](https://github.com/vercel/next.js/security/advisories/GHSA-ccxq-p9j9-rxm5) (vendor advisory published 2026-12-15 in the [Next.js December 2026 security release](https://nextjs.org/blog/december-2026-security-release); not yet in the global GitHub Advisory Database or OSV)
- CVE: CVE-2026-154807
- Severity: Moderate
- CISA known-exploited: No
- Summary: Turbopack font fetching trusts compromised certificate authorities
- Package: `next` (npm), direct dependency
- Affected versions: next >= 16.0.0, <= 16.5.1; next >= 15.0.0, <= 15.5.29
- Installed 16.4.5 at `node_modules/next` in `package-lock.json`. Fixed in 16.5.2. Patch: Run `npm install next@16.5.2` (keep `eslint-config-next` on the same version if present). Confirm with `npm ls next`, then run the tests and build.
- Issue: #26 (https://github.com/timothyryner/marketplace-hub/issues/26)

### GHSA-mc5p-3gj7-h877: es-toolkit (High)
<!-- securitybot-id: GHSA-mc5p-3gj7-h877|npm|es-toolkit -->
- Status: Resolved (verified 2026-12-22 UTC: the default branch no longer resolves an affected version; now resolves es-toolkit 1.54.0)
- Advisory: [GHSA-mc5p-3gj7-h877](https://github.com/advisories/GHSA-mc5p-3gj7-h877)
- CVE: CVE-2026-144776
- Severity: High
- CISA known-exploited: No
- Summary: es-toolkit `compat` `template` compiles attacker-controlled options into executable source (three injection sites)
- Package: `es-toolkit` (npm), transitive dependency
- Affected versions: >= 1.26.0, < 1.53.1
- Installed 1.45.1 at `node_modules/es-toolkit` in `package-lock.json` (transitive, via recharts 3.8.1). Fixed in 1.53.1. Patch: Transitive dependency. Run `npm update es-toolkit`; if `npm ls es-toolkit` still shows 1.45.1, add `"overrides": {"es-toolkit": "^1.53.1"}` to `package.json` and run `npm install`. 1.53.1 is within recharts' `^1.39.3` range. `npm update es-toolkit` resolved 1.54.0.
- Tracking issue: [#24](https://github.com/timothyryner/marketplace-hub/issues/24)

### GHSA-37g9-w4hg-h9qr: ws (High)
<!-- securitybot-id: GHSA-37g9-w4hg-h9qr|npm|ws -->
- Status: Resolved (verified 2026-12-01 CST: the default branch no longer resolves an affected version; now resolves ws 8.23.1)
- Advisory: [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)
- CVE: CVE-2026-140009
- Severity: High
- CISA known-exploited: No
- Summary: ws: Memory exhaustion DoS via unbounded automatic pong responses
- Package: `ws` (npm), transitive dependency
- Affected versions: >= 8.0.0, < 8.23.0
- Installed 8.22.0 at `node_modules/ws` in `package-lock.json` (transitive, via @supabase/realtime-js 2.103.0, pulled in through @supabase/supabase-js). Fixed in 8.23.0. Patch: add `"overrides": {"ws": "^8.23.0"}` to `package.json` (merge into any existing `overrides` object), run `npm install`, and confirm with `npm ls ws` that every copy resolves to 8.23.0 or later; then run the tests and build.
- Tracking issue: [#21](https://github.com/timothyryner/marketplace-hub/issues/21)

### minimatch (Moderate): 2 advisories
<!-- securitybot-id: GHSA-g3hv-75wg-m249|npm|minimatch -->
<!-- securitybot-id: GHSA-c859-jr93-m5j4|npm|minimatch -->
- Status: Resolved (verified 2026-12-01 CST: the default branch no longer resolves an affected version; now resolves minimatch 3.1.5, 11.0.10)
- Advisories (both Moderate, none withdrawn, none on the CISA KEV list):
  - [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) CVE-2026-118764 (CVSS 4.0 6.9): potential denial of service via globparts amplification. Affected `>= 7.0.0, < 11.0.1`. Fixed in 11.0.1.
  - [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) CVE-2026-140006 (CVSS 3.1 5.4): minimatch.escape() output matches more or less than the literal input. Affected `>= 7.4.0, <= 11.0.7`. Fixed in 11.0.8.
- Package: `minimatch` (npm), transitive dependency
- Installed 10.2.5 at `node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch` in `package-lock.json` (dev, via @typescript-eslint/typescript-estree 8.58.1). The hoisted 3.1.5 copy is outside every range above. [GHSA-hqmv-qgp3-jx75](https://github.com/advisories/GHSA-hqmv-qgp3-jx75) (CVE-2026-140007, Moderate, `>= 11.0.3, <= 11.0.7`) does not hit the installed copies. Do not stop at 11.0.1–11.0.7: 11.0.0–11.0.6 are High via [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw), 11.0.3–11.0.7 are also Moderate via GHSA-hqmv-qgp3-jx75, and 11.0.7 is still Moderate via GHSA-c859-jr93-m5j4. Lowest version that clears both advisories: 11.0.8. Patch: add a nested override `"@typescript-eslint/typescript-estree": { "minimatch": "^11.0.8" }` in `package.json` (preferred, so the unaffected 3.1.5 copy is left alone). A top-level `"minimatch": "^11.0.8"` override is fine only if it does not break packages that need minimatch 3. Run `npm install`, and confirm with `npm ls minimatch` that the 10.2.5 copy resolves to 11.0.8 or later (or upgrade the parent package once it ships a release that depends on a fixed minimatch); then run the tests and build, since this is a major-version jump for the 10.x copy.
- Tracking issue: [#22](https://github.com/timothyryner/marketplace-hub/issues/22)

### GHSA-ghv9-86vm-4v8m: cross-spawn (Critical)
<!-- securitybot-id: GHSA-ghv9-86vm-4v8m|npm|cross-spawn -->
- Status: Resolved (verified 2026-12-01 CST: the default branch no longer resolves an affected version; now resolves cross-spawn 7.1.2)
- Advisory: [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)
- CVE: CVE-2026-137199
- Severity: Critical
- CISA known-exploited: No
- Summary: cross-spawn: Command injection on Windows when spawning batch files
- Package: `cross-spawn` (npm), transitive dependency
- Affected versions: >= 7.0.0, < 7.1.0
- Installed 7.0.6 at `node_modules/cross-spawn` in `package-lock.json` (transitive, via eslint 9.39.4). Fixed in 7.1.0. Patch: add `"overrides": {"cross-spawn": "^7.1.0"}` to the package.json next to each listed lockfile (merge into any existing `overrides` object), run `npm install`, and confirm with `npm ls cross-spawn` that every copy resolves to 7.1.0 or later; then run the tests and build.
- Tracking issue: [#19](https://github.com/timothyryner/marketplace-hub/issues/19)

### GHSA-mfr8-8qww-v76h: next (High)
<!-- securitybot-id: GHSA-mfr8-8qww-v76h|npm|next -->
- Status: Resolved (verified 2026-11-20 CST: the default branch no longer resolves an affected version; now resolves next 16.4.5)
- Advisory: [GHSA-mfr8-8qww-v76h](https://github.com/vercel/next.js/security/advisories/GHSA-mfr8-8qww-v76h) (vendor advisory published 2026-11-03; also see [Next.js November 2026 security release](https://nextjs.org/blog/november-2026-security-release))
- CVE: CVE-2026-119790
- Severity: High (rated High in the Next.js November 2026 security release notes; the GitHub advisory lists Medium)
- CISA known-exploited: No
- Summary: Information disclosure across root params in Next.js when a 'use cache' function is called through unstable_cache() (only apps with Cache Components enabled)
- Package: `next` (npm), direct dependency
- Affected versions: >= 16.3.0, < 16.4.5
- Installed 16.4.3 at `node_modules/next` in `package-lock.json`. Fixed in 16.4.5. Patch: `npm install next@16.4.5` (keep `eslint-config-next` on the same version if present), confirm with `npm ls next` that `package-lock.json` resolves next 16.4.5 or later, then run the tests and build.

### GHSA-vvgp-ww4w-46vf: next (Moderate)
<!-- securitybot-id: GHSA-vvgp-ww4w-46vf|npm|next -->
- Status: Resolved (verified 2026-11-20 CST: the default branch no longer resolves an affected version; now resolves next 16.4.5)
- Advisory: [GHSA-vvgp-ww4w-46vf](https://github.com/vercel/next.js/security/advisories/GHSA-vvgp-ww4w-46vf) (vendor advisory published 2026-11-03; also see [Next.js November 2026 security release](https://nextjs.org/blog/november-2026-security-release))
- CVE: CVE-2026-119350
- Severity: Moderate
- CISA known-exploited: No
- Summary: Cache poisoning of shared fallback shells in Cache Components via request-supplied placeholder route params (only self-hosted `next start` apps with `cacheComponents: true` and Partial Prefetching off; workaround is `partialPrefetching: true`)
- Package: `next` (npm), direct dependency
- Affected versions: >= 16.4.0, < 16.4.5
- Installed 16.4.3 at `node_modules/next` in `package-lock.json`. Fixed in 16.4.5. Patch: `npm install next@16.4.5` (keep `eslint-config-next` on the same version if present), confirm with `npm ls next` that `package-lock.json` resolves next 16.4.5 or later, then run the tests and build.

### GHSA-pc58-hwjq-p385: next (Moderate)
<!-- securitybot-id: GHSA-pc58-hwjq-p385|npm|next -->
- Status: Resolved (verified 2026-11-20 CST: the default branch no longer resolves an affected version; now resolves next 16.4.5)
- Advisory: [GHSA-pc58-hwjq-p385](https://github.com/vercel/next.js/security/advisories/GHSA-pc58-hwjq-p385) (vendor advisory published 2026-11-03; also see [Next.js November 2026 security release](https://nextjs.org/blog/november-2026-security-release))
- CVE: CVE-2026-119348
- Severity: Moderate
- CISA known-exploited: No
- Summary: Cross-client response injection and disclosure in self-hosted Next.js applications forwarding fetched responses
- Package: `next` (npm), direct dependency
- Affected versions: < 15.5.29; >= 16.0.0, < 16.4.5
- Installed 16.4.3 at `node_modules/next` in `package-lock.json`. Fixed in 16.4.5. Patch: `npm install next@16.4.5` (keep `eslint-config-next` on the same version if present), confirm with `npm ls next` that `package-lock.json` resolves next 16.4.5 or later, then run the tests and build.

### GHSA-2464-fhr4-w9xw: next (Critical)
<!-- securitybot-id: GHSA-2464-fhr4-w9xw|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-2464-fhr4-w9xw](https://github.com/advisories/GHSA-2464-fhr4-w9xw)
- Severity: Critical
- CISA known-exploited: No
- Summary: Next.js: Unauthenticated Remote Code Execution in Image Optimization API when SVG files are used
- Package: `next` (npm)
- Affected versions: >= 10.0.0, < 15.5.28; >= 16.0.0, < 16.4.1
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.4.1. Patch: `npm install next@16.4.1`
- Tracking issue: [#1](https://github.com/timothyryner/marketplace-hub/issues/1)

### GHSA-2xp9-vwfh-vxw4: next (Critical)
<!-- securitybot-id: GHSA-2xp9-vwfh-vxw4|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-2xp9-vwfh-vxw4](https://github.com/advisories/GHSA-2xp9-vwfh-vxw4)
- Severity: Critical
- CISA known-exploited: No
- Summary: Next.js: Unauthenticated Remote Code Execution in Image Optimization API when AVIF files are used
- Package: `next` (npm)
- Affected versions: >= 10.0.0, < 15.5.24; >= 16.0.0, < 16.3.3
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.3. Patch: `npm install next@16.3.3`
- Tracking issue: [#2](https://github.com/timothyryner/marketplace-hub/issues/2)

### GHSA-673q-mjm6-r5xr: next (Critical)
<!-- securitybot-id: GHSA-673q-mjm6-r5xr|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-673q-mjm6-r5xr](https://github.com/advisories/GHSA-673q-mjm6-r5xr)
- Severity: Critical
- CISA known-exploited: No
- Summary: Next.js: Unauthenticated Remote Code Execution in `use cache` functions returning typed arrays
- Package: `next` (npm)
- Affected versions: >= 16.0.0, < 16.4.1
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.4.1. Patch: `npm install next@16.4.1`
- Tracking issue: [#3](https://github.com/timothyryner/marketplace-hub/issues/3)

### GHSA-p293-qw3h-jr36: next (Critical)
<!-- securitybot-id: GHSA-p293-qw3h-jr36|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-p293-qw3h-jr36](https://github.com/advisories/GHSA-p293-qw3h-jr36)
- CVE: CVE-2026-75604
- Severity: Critical
- CISA known-exploited: No
- Summary: Next.js: Unauthenticated Remote Code Execution on windows-hosted servers
- Package: `next` (npm)
- Affected versions: >= 13.4.0, < 15.5.24; >= 16.0.0, < 16.3.3
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.3. Patch: `npm install next@16.3.3`
- Tracking issue: [#4](https://github.com/timothyryner/marketplace-hub/issues/4)

### GHSA-vcvr-r3jv-pc5j: next (Critical)
<!-- securitybot-id: GHSA-vcvr-r3jv-pc5j|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-vcvr-r3jv-pc5j](https://github.com/advisories/GHSA-vcvr-r3jv-pc5j)
- Severity: Critical
- CISA known-exploited: No
- Summary: Next.js: Remote Code Execution in next/og ImageResponse
- Package: `next` (npm)
- Affected versions: >= 16.2.0, < 16.3.6
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.6. Patch: `npm install next@16.3.6`
- Tracking issue: [#5](https://github.com/timothyryner/marketplace-hub/issues/5)

### GHSA-3jxr-9vmj-r5cp: brace-expansion (High)
<!-- securitybot-id: GHSA-3jxr-9vmj-r5cp|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-3jxr-9vmj-r5cp](https://github.com/advisories/GHSA-3jxr-9vmj-r5cp)
- CVE: CVE-2026-13149
- Severity: High
- CISA known-exploited: No
- Summary: brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups
- Package: `brace-expansion` (npm)
- Affected versions: < 1.1.16; >= 2.0.0, < 2.1.2; >= 3.0.0, < 5.0.7
- Installed 1.1.13 in `package-lock.json`. Fixed in 1.1.16. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 1.1.13, add `"overrides": {"brace-expansion": "^1.1.16"}` to `package.json` and run `npm install`.
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.7. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.7"}` to `package.json` and run `npm install`.
- Tracking issue: [#7](https://github.com/timothyryner/marketplace-hub/issues/7)

### GHSA-6j4f-fj2g-mc7p: brace-expansion (High)
<!-- securitybot-id: GHSA-6j4f-fj2g-mc7p|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-6j4f-fj2g-mc7p](https://github.com/advisories/GHSA-6j4f-fj2g-mc7p)
- CVE: CVE-2026-102276
- Severity: High
- CISA known-exploited: No
- Summary: brace-expansion: DoS via uncontrolled recursion in parseCommaParts causing stack exhaustion
- Package: `brace-expansion` (npm)
- Affected versions: < 1.1.19; >= 2.0.0, < 2.1.5; >= 3.0.0, < 3.0.7; >= 4.0.0, < 5.0.10
- Installed 1.1.13 in `package-lock.json`. Fixed in 1.1.19. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 1.1.13, add `"overrides": {"brace-expansion": "^1.1.19"}` to `package.json` and run `npm install`.
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.10. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.10"}` to `package.json` and run `npm install`.
- Tracking issue: [#7](https://github.com/timothyryner/marketplace-hub/issues/7)

### GHSA-mh99-v99m-4gvg: brace-expansion (High)
<!-- securitybot-id: GHSA-mh99-v99m-4gvg|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-mh99-v99m-4gvg](https://github.com/advisories/GHSA-mh99-v99m-4gvg)
- CVE: CVE-2026-14257
- Severity: High
- CISA known-exploited: No
- Summary: brace-expansion: DoS via unbounded expansion length causing an out-of-memory process crash
- Package: `brace-expansion` (npm)
- Affected versions: < 1.1.17; >= 2.0.0, < 2.1.3; >= 3.0.0, < 3.0.3; >= 4.0.0, < 5.0.8
- Installed 1.1.13 in `package-lock.json`. Fixed in 1.1.17. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 1.1.13, add `"overrides": {"brace-expansion": "^1.1.17"}` to `package.json` and run `npm install`.
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.8. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.8"}` to `package.json` and run `npm install`.
- Tracking issue: [#7](https://github.com/timothyryner/marketplace-hub/issues/7)

### GHSA-qhr7-859c-m2p7: brace-expansion (High)
<!-- securitybot-id: GHSA-qhr7-859c-m2p7|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-qhr7-859c-m2p7](https://github.com/advisories/GHSA-qhr7-859c-m2p7)
- CVE: CVE-2026-102278
- Severity: High
- CISA known-exploited: No
- Summary: brace-expansion: DoS via uncontrolled recursion on nested brace groups causing stack exhaustion
- Package: `brace-expansion` (npm)
- Affected versions: < 1.1.20; >= 2.0.0, < 2.1.6; >= 3.0.0, < 3.0.8; >= 4.0.0, < 5.0.11
- Installed 1.1.13 in `package-lock.json`. Fixed in 1.1.20. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 1.1.13, add `"overrides": {"brace-expansion": "^1.1.20"}` to `package.json` and run `npm install`.
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.11. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.11"}` to `package.json` and run `npm install`.
- Tracking issue: [#7](https://github.com/timothyryner/marketplace-hub/issues/7)

### GHSA-rgw5-rvv9-x895: brace-expansion (High)
<!-- securitybot-id: GHSA-rgw5-rvv9-x895|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-rgw5-rvv9-x895](https://github.com/advisories/GHSA-rgw5-rvv9-x895)
- CVE: CVE-2026-69152
- Severity: High
- CISA known-exploited: No
- Summary: brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation
- Package: `brace-expansion` (npm)
- Affected versions: < 1.1.18; >= 2.0.0, < 2.1.4; >= 3.0.0, < 3.0.6; >= 4.0.0, < 5.0.9
- Installed 1.1.13 in `package-lock.json`. Fixed in 1.1.18. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 1.1.13, add `"overrides": {"brace-expansion": "^1.1.18"}` to `package.json` and run `npm install`.
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.9. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.9"}` to `package.json` and run `npm install`.
- Tracking issue: [#7](https://github.com/timothyryner/marketplace-hub/issues/7)

### GHSA-73wf-gq98-2v4g: browserslist (High)
<!-- securitybot-id: GHSA-73wf-gq98-2v4g|npm|browserslist -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-73wf-gq98-2v4g](https://github.com/advisories/GHSA-73wf-gq98-2v4g)
- CVE: CVE-2026-73088
- Severity: High
- CISA known-exploited: No
- Summary: Browserslist: Uncaught crash / prototype write via untrusted browserslist-stats.json custom stats (normalizeStats)
- Package: `browserslist` (npm)
- Affected versions: < 4.28.7
- Installed 4.28.2 in `package-lock.json`. Fixed in 4.28.7. Patch: Transitive dependency. Run `npm update browserslist`; if `npm ls browserslist` still shows 4.28.2, add `"overrides": {"browserslist": "^4.28.7"}` to `package.json` and run `npm install`.
- Tracking issue: [#8](https://github.com/timothyryner/marketplace-hub/issues/8)

### GHSA-c83g-rgw3-j3cx: browserslist (High)
<!-- securitybot-id: GHSA-c83g-rgw3-j3cx|npm|browserslist -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-c83g-rgw3-j3cx](https://github.com/advisories/GHSA-c83g-rgw3-j3cx)
- CVE: CVE-2026-73089
- Severity: High
- CISA known-exploited: No
- Summary: Browserslist: Unbounded memory growth (no cache eviction) via distinct query results, leading to eventual OOM
- Package: `browserslist` (npm)
- Affected versions: < 4.28.7
- Installed 4.28.2 in `package-lock.json`. Fixed in 4.28.7. Patch: Transitive dependency. Run `npm update browserslist`; if `npm ls browserslist` still shows 4.28.2, add `"overrides": {"browserslist": "^4.28.7"}` to `package.json` and run `npm install`.
- Tracking issue: [#8](https://github.com/timothyryner/marketplace-hub/issues/8)

### GHSA-2883-xcg3-v3hh: js-yaml (High)
<!-- securitybot-id: GHSA-2883-xcg3-v3hh|npm|js-yaml -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-2883-xcg3-v3hh](https://github.com/advisories/GHSA-2883-xcg3-v3hh)
- CVE: CVE-2026-84375
- Severity: High
- CISA known-exploited: No
- Summary: js-yaml: maxTotalMergeKeys does not limit CPU use for empty merge sources
- Package: `js-yaml` (npm)
- Affected versions: >= 3.0.0, < 3.15.2; >= 4.0.0, < 4.3.2
- Installed 4.1.1 in `package-lock.json`. Fixed in 4.3.2. Patch: Transitive dependency. Run `npm update js-yaml`; if `npm ls js-yaml` still shows 4.1.1, add `"overrides": {"js-yaml": "^4.3.2"}` to `package.json` and run `npm install`.
- Tracking issue: [#9](https://github.com/timothyryner/marketplace-hub/issues/9)

### GHSA-52cp-r559-cp3m: js-yaml (High)
<!-- securitybot-id: GHSA-52cp-r559-cp3m|npm|js-yaml -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-52cp-r559-cp3m](https://github.com/advisories/GHSA-52cp-r559-cp3m)
- CVE: CVE-2026-59869
- Severity: High
- CISA known-exploited: No
- Summary: js-yaml: YAML merge-key chains can force quadratic CPU consumption
- Package: `js-yaml` (npm)
- Affected versions: >= 3.0.0, < 3.15.0; >= 4.0.0, < 4.3.0
- Installed 4.1.1 in `package-lock.json`. Fixed in 4.3.0. Patch: Transitive dependency. Run `npm update js-yaml`; if `npm ls js-yaml` still shows 4.1.1, add `"overrides": {"js-yaml": "^4.3.0"}` to `package.json` and run `npm install`.
- Tracking issue: [#9](https://github.com/timothyryner/marketplace-hub/issues/9)

### GHSA-5p4m-2wfm-xmqj: js-yaml (High)
<!-- securitybot-id: GHSA-5p4m-2wfm-xmqj|npm|js-yaml -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-5p4m-2wfm-xmqj](https://github.com/advisories/GHSA-5p4m-2wfm-xmqj)
- Severity: High
- CISA known-exploited: No
- Summary: JS-YAML: Quadratic CPU consumption in !!omap resolution (3.x and 4.x) — CVE-2026-59870 fix not backported
- Package: `js-yaml` (npm)
- Affected versions: >= 3.0.0, < 3.15.1; >= 4.0.0, < 4.3.1
- Installed 4.1.1 in `package-lock.json`. Fixed in 4.3.1. Patch: Transitive dependency. Run `npm update js-yaml`; if `npm ls js-yaml` still shows 4.1.1, add `"overrides": {"js-yaml": "^4.3.1"}` to `package.json` and run `npm install`.
- Tracking issue: [#9](https://github.com/timothyryner/marketplace-hub/issues/9)

### GHSA-28wg-ghj8-5hjv: nanoid (High)
<!-- securitybot-id: GHSA-28wg-ghj8-5hjv|npm|nanoid -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-28wg-ghj8-5hjv](https://github.com/advisories/GHSA-28wg-ghj8-5hjv)
- CVE: CVE-2026-67214
- Severity: High
- CISA known-exploited: No
- Summary: nanoid: non-secure generators can loop indefinitely with negative size
- Package: `nanoid` (npm)
- Affected versions: < 3.3.16; >= 4.0.0, < 5.1.16
- Installed 3.3.11 in `package-lock.json`. Fixed in 3.3.16. Patch: Transitive dependency. Run `npm update nanoid`; if `npm ls nanoid` still shows 3.3.11, add `"overrides": {"nanoid": "^3.3.16"}` to `package.json` and run `npm install`.
- Tracking issue: [#10](https://github.com/timothyryner/marketplace-hub/issues/10)

### GHSA-2v37-7h3g-55p8: nanoid (High)
<!-- securitybot-id: GHSA-2v37-7h3g-55p8|npm|nanoid -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-2v37-7h3g-55p8](https://github.com/advisories/GHSA-2v37-7h3g-55p8)
- CVE: CVE-2026-67213
- Severity: High
- CISA known-exploited: No
- Summary: nanoid: custom generators can loop indefinitely when size is zero
- Package: `nanoid` (npm)
- Affected versions: < 3.3.18; >= 4.0.0, < 5.1.6
- Installed 3.3.11 in `package-lock.json`. Fixed in 3.3.18. Patch: Transitive dependency. Run `npm update nanoid`; if `npm ls nanoid` still shows 3.3.11, add `"overrides": {"nanoid": "^3.3.18"}` to `package.json` and run `npm install`.
- Tracking issue: [#10](https://github.com/timothyryner/marketplace-hub/issues/10)

### GHSA-xwg4-73v4-xw9w: nanoid (High)
<!-- securitybot-id: GHSA-xwg4-73v4-xw9w|npm|nanoid -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-xwg4-73v4-xw9w](https://github.com/advisories/GHSA-xwg4-73v4-xw9w)
- CVE: CVE-2026-73086
- Severity: High
- CISA known-exploited: No
- Summary: nanoid: Integer Overflow or Wraparound
- Package: `nanoid` (npm)
- Affected versions: < 3.3.12; >= 4.0.0, < 5.1.11
- Installed 3.3.11 in `package-lock.json`. Fixed in 3.3.12. Patch: Transitive dependency. Run `npm update nanoid`; if `npm ls nanoid` still shows 3.3.11, add `"overrides": {"nanoid": "^3.3.12"}` to `package.json` and run `npm install`.
- Tracking issue: [#10](https://github.com/timothyryner/marketplace-hub/issues/10)

### GHSA-267c-6grr-h53f: next (High)
<!-- securitybot-id: GHSA-267c-6grr-h53f|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-267c-6grr-h53f](https://github.com/advisories/GHSA-267c-6grr-h53f)
- CVE: CVE-2026-44575
- Severity: High
- CISA known-exploited: No
- Summary: Next.js has a Middleware / Proxy bypass in App Router applications via segment-prefetch routes
- Package: `next` (npm)
- Affected versions: >= 15.2.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-26hh-7cqf-hhc6: next (High)
<!-- securitybot-id: GHSA-26hh-7cqf-hhc6|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-26hh-7cqf-hhc6](https://github.com/advisories/GHSA-26hh-7cqf-hhc6)
- CVE: CVE-2026-45109
- Severity: High
- CISA known-exploited: No
- Summary: Next.js has a Middleware / Proxy bypass in App Router applications via segment-prefetch routes - Incomplete Fix Follow-Up
- Package: `next` (npm)
- Affected versions: >= 15.2.0, < 15.5.18; >= 16.0.0, < 16.2.6
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.6. Patch: `npm install next@16.2.6`

### GHSA-36qx-fr4f-26g5: next (High)
<!-- securitybot-id: GHSA-36qx-fr4f-26g5|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-36qx-fr4f-26g5](https://github.com/advisories/GHSA-36qx-fr4f-26g5)
- CVE: CVE-2026-44573
- Severity: High
- CISA known-exploited: No
- Summary: Next.js has a Middleware / Proxy bypass in Pages Router applications using i18n
- Package: `next` (npm)
- Affected versions: >= 12.2.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-492v-c6pp-mqqv: next (High)
<!-- securitybot-id: GHSA-492v-c6pp-mqqv|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-492v-c6pp-mqqv](https://github.com/advisories/GHSA-492v-c6pp-mqqv)
- CVE: CVE-2026-44574
- Severity: High
- CISA known-exploited: No
- Summary: Next.js has a Middleware / Proxy bypass through dynamic route parameter injection
- Package: `next` (npm)
- Affected versions: >= 15.4.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-6gpp-xcg3-4w24: next (High)
<!-- securitybot-id: GHSA-6gpp-xcg3-4w24|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-6gpp-xcg3-4w24](https://github.com/advisories/GHSA-6gpp-xcg3-4w24)
- CVE: CVE-2026-64642
- Severity: High
- CISA known-exploited: No
- Summary: Next.js: Middleware / Proxy bypass in App Router applications using Turbopack and single locale
- Package: `next` (npm)
- Affected versions: >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-89xv-2m56-2m9x: next (High)
<!-- securitybot-id: GHSA-89xv-2m56-2m9x|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-89xv-2m56-2m9x](https://github.com/advisories/GHSA-89xv-2m56-2m9x)
- CVE: CVE-2026-64649
- Severity: High
- CISA known-exploited: No
- Summary: Next.js: Server-Side Request Forgery in Server Actions on custom servers
- Package: `next` (npm)
- Affected versions: >= 14.1.1, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-8h8q-6873-q5fj: next (High)
<!-- securitybot-id: GHSA-8h8q-6873-q5fj|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-8h8q-6873-q5fj](https://github.com/advisories/GHSA-8h8q-6873-q5fj)
- Severity: High
- CISA known-exploited: No
- Summary: Next.js Vulnerable to Denial of Service with Server Components
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-c4j6-fc7j-m34r: next (High)
<!-- securitybot-id: GHSA-c4j6-fc7j-m34r|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-c4j6-fc7j-m34r](https://github.com/advisories/GHSA-c4j6-fc7j-m34r)
- CVE: CVE-2026-44578
- Severity: High
- CISA known-exploited: No
- Summary: Next.js vulnerable to server-side request forgery in applications using WebSocket upgrades
- Package: `next` (npm)
- Affected versions: >= 13.4.13, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-cjq9-62q9-8jv4: next (High)
<!-- securitybot-id: GHSA-cjq9-62q9-8jv4|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-cjq9-62q9-8jv4](https://github.com/advisories/GHSA-cjq9-62q9-8jv4)
- CVE: CVE-2026-94483
- Severity: High
- CISA known-exploited: No
- Summary: Next.js has Server-Side Request Forgery in Image Optimization
- Package: `next` (npm)
- Affected versions: >= 16.0.0, < 16.3.8
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.8. Patch: `npm install next@16.3.8`

### GHSA-m99w-x7hq-7vfj: next (High)
<!-- securitybot-id: GHSA-m99w-x7hq-7vfj|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-m99w-x7hq-7vfj](https://github.com/advisories/GHSA-m99w-x7hq-7vfj)
- CVE: CVE-2026-64641
- Severity: High
- CISA known-exploited: No
- Summary: Next.js: Denial of Service in App Router using Server Actions
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-mg66-mrh9-m8jx: next (High)
<!-- securitybot-id: GHSA-mg66-mrh9-m8jx|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-mg66-mrh9-m8jx](https://github.com/advisories/GHSA-mg66-mrh9-m8jx)
- CVE: CVE-2026-44579
- Severity: High
- CISA known-exploited: No
- Summary: Next.js vulnerable to Denial of Service via connection exhaustion in applications using Cache Components
- Package: `next` (npm)
- Affected versions: >= 15.0.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-p3m5-59mp-jv5r: next (High)
<!-- securitybot-id: GHSA-p3m5-59mp-jv5r|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-p3m5-59mp-jv5r](https://github.com/advisories/GHSA-p3m5-59mp-jv5r)
- CVE: CVE-2026-94482
- Severity: High
- CISA known-exploited: No
- Summary: Next.js: Denial of Service in App Router using Server Actions
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.28; >= 16.0.0, < 16.4.1
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.4.1. Patch: `npm install next@16.4.1`

### GHSA-p9j2-gv94-2wf4: next (High)
<!-- securitybot-id: GHSA-p9j2-gv94-2wf4|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-p9j2-gv94-2wf4](https://github.com/advisories/GHSA-p9j2-gv94-2wf4)
- CVE: CVE-2026-64645
- Severity: High
- CISA known-exploited: No
- Summary: Next.js: Server-Side Request Forgery in rewrites via attacker-controlled destination hostname
- Package: `next` (npm)
- Affected versions: >= 12.0.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-6g55-p6wh-862q: postcss (High)
<!-- securitybot-id: GHSA-6g55-p6wh-862q|npm|postcss -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-6g55-p6wh-862q](https://github.com/advisories/GHSA-6g55-p6wh-862q)
- CVE: CVE-2026-45623
- Severity: High
- CISA known-exploited: No
- Summary: PostCSS: Arbitrary file read and information disclosure via attacker-controlled sourceMappingURL in CSS comments
- Package: `postcss` (npm)
- Affected versions: < 8.5.12
- Installed 8.4.31 in `package-lock.json`. Fixed in 8.5.12. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.4.31, add `"overrides": {"postcss": "^8.5.12"}` to `package.json` and run `npm install`.
- Installed 8.5.9 in `package-lock.json`. Fixed in 8.5.12. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.5.9, add `"overrides": {"postcss": "^8.5.12"}` to `package.json` and run `npm install`.
- Tracking issue: [#11](https://github.com/timothyryner/marketplace-hub/issues/11)

### GHSA-r28c-9q8g-f849: postcss (High)
<!-- securitybot-id: GHSA-r28c-9q8g-f849|npm|postcss -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-r28c-9q8g-f849](https://github.com/advisories/GHSA-r28c-9q8g-f849)
- CVE: CVE-2026-73646
- Severity: High
- CISA known-exploited: No
- Summary: PostCSS: Path Traversal in Previous Source Map Auto-Loading (sourceMappingURL) leads to Arbitrary .map File Disclosure
- Package: `postcss` (npm)
- Affected versions: < 8.5.18
- Installed 8.4.31 in `package-lock.json`. Fixed in 8.5.18. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.4.31, add `"overrides": {"postcss": "^8.5.18"}` to `package.json` and run `npm install`.
- Installed 8.5.9 in `package-lock.json`. Fixed in 8.5.18. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.5.9, add `"overrides": {"postcss": "^8.5.18"}` to `package.json` and run `npm install`.
- Tracking issue: [#11](https://github.com/timothyryner/marketplace-hub/issues/11)

### GHSA-f88m-g3jw-g9cj: sharp (High)
<!-- securitybot-id: GHSA-f88m-g3jw-g9cj|npm|sharp -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-f88m-g3jw-g9cj](https://github.com/advisories/GHSA-f88m-g3jw-g9cj)
- CVE: CVE-2026-114113
- Severity: High
- CISA known-exploited: No
- Summary: sharp inherited vulnerabilities in libvips: CVE-2026-33327, CVE-2026-33328, CVE-2026-35590, CVE-2026-35591
- Package: `sharp` (npm)
- Affected versions: < 0.35.0
- Installed 0.34.5 in `package-lock.json`. Fixed in 0.35.0. Patch: Transitive dependency. Run `npm update sharp`; if `npm ls sharp` still shows 0.34.5, add `"overrides": {"sharp": "^0.35.0"}` to `package.json` and run `npm install`.
- Tracking issue: [#12](https://github.com/timothyryner/marketplace-hub/issues/12)

### GHSA-rgj7-g3m4-5g8c: sharp (High)
<!-- securitybot-id: GHSA-rgj7-g3m4-5g8c|npm|sharp -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-rgj7-g3m4-5g8c](https://github.com/advisories/GHSA-rgj7-g3m4-5g8c)
- CVE: CVE-2026-114112
- Severity: High
- CISA known-exploited: No
- Summary: sharp: Vulnerabilities in libheif: GHSA-g89c-p67h-r497 and GHSA-2jg2-4ch7-h545
- Package: `sharp` (npm)
- Affected versions: < 0.35.4
- Installed 0.34.5 in `package-lock.json`. Fixed in 0.35.4. Patch: Transitive dependency. Run `npm update sharp`; if `npm ls sharp` still shows 0.34.5, add `"overrides": {"sharp": "^0.35.4"}` to `package.json` and run `npm install`.
- Tracking issue: [#12](https://github.com/timothyryner/marketplace-hub/issues/12)

### GHSA-wq5f-xc86-pv6w: sharp (High)
<!-- securitybot-id: GHSA-wq5f-xc86-pv6w|npm|sharp -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-wq5f-xc86-pv6w](https://github.com/advisories/GHSA-wq5f-xc86-pv6w)
- CVE: CVE-2026-114111
- Severity: High
- CISA known-exploited: No
- Summary: sharp : Vulnerability in librsvg dependency CVE-2026-96889
- Package: `sharp` (npm)
- Affected versions: < 0.35.5
- Installed 0.34.5 in `package-lock.json`. Fixed in 0.35.5. Patch: Transitive dependency. Run `npm update sharp`; if `npm ls sharp` still shows 0.34.5, add `"overrides": {"sharp": "^0.35.5"}` to `package.json` and run `npm install`.
- Tracking issue: [#12](https://github.com/timothyryner/marketplace-hub/issues/12)

### GHSA-68fv-2mgg-jv7q: source-map-js (High)
<!-- securitybot-id: GHSA-68fv-2mgg-jv7q|npm|source-map-js -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-68fv-2mgg-jv7q](https://github.com/advisories/GHSA-68fv-2mgg-jv7q)
- CVE: CVE-2026-93749
- Severity: High
- CISA known-exploited: No
- Summary: source-map-js allows event-loop denial of service through indexed source-map section offsets
- Package: `source-map-js` (npm)
- Affected versions: >= 1.0.0, < 1.2.2
- Installed 1.2.1 in `package-lock.json`. Fixed in 1.2.2. Patch: Transitive dependency. Run `npm update source-map-js`; if `npm ls source-map-js` still shows 1.2.1, add `"overrides": {"source-map-js": "^1.2.2"}` to `package.json` and run `npm install`.
- Tracking issue: [#13](https://github.com/timothyryner/marketplace-hub/issues/13)

### GHSA-96hv-2xvq-fx4p: ws (High)
<!-- securitybot-id: GHSA-96hv-2xvq-fx4p|npm|ws -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-96hv-2xvq-fx4p](https://github.com/advisories/GHSA-96hv-2xvq-fx4p)
- CVE: CVE-2026-48779
- Severity: High
- CISA known-exploited: No
- Summary: ws: Memory exhaustion DoS from tiny fragments and data chunks
- Package: `ws` (npm)
- Affected versions: >= 1.1.0, < 5.2.5; >= 6.0.0, < 6.2.4; >= 7.0.0, < 7.5.11; >= 8.0.0, < 8.21.0
- Installed 8.20.0 in `package-lock.json`. Fixed in 8.21.0. Patch: Transitive dependency. Run `npm update ws`; if `npm ls ws` still shows 8.20.0, add `"overrides": {"ws": "^8.21.0"}` to `package.json` and run `npm install`.
- Tracking issue: [#14](https://github.com/timothyryner/marketplace-hub/issues/14)

### GHSA-mrhx-c7xc-m3w5: zod (High)
<!-- securitybot-id: GHSA-mrhx-c7xc-m3w5|npm|zod -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5)
- CVE: CVE-2023-54404
- Severity: High
- CISA known-exploited: No
- Summary: Zod can exhaust memory while validating oversized constrained collections
- Package: `zod` (npm)
- Affected versions: < 4.6.6
- Installed 4.3.6 in `package-lock.json`. Fixed in 4.6.6. Patch: Transitive dependency. Run `npm update zod`; if `npm ls zod` still shows 4.3.6, add `"overrides": {"zod": "^4.6.6"}` to `package.json` and run `npm install`.
- Tracking issue: [#15](https://github.com/timothyryner/marketplace-hub/issues/15)

### GHSA-p498-v437-472g: @humanfs/node (Moderate)
<!-- securitybot-id: GHSA-p498-v437-472g|npm|@humanfs/node -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-p498-v437-472g](https://github.com/advisories/GHSA-p498-v437-472g)
- Severity: Moderate
- CISA known-exploited: No
- Summary: humanfs: Recursive copy follows symlinked files and copies data from outside the source tree
- Package: `@humanfs/node` (npm)
- Affected versions: < 0.16.8
- Installed 0.16.7 in `package-lock.json`. Fixed in 0.16.8. Patch: Transitive dependency. Run `npm update @humanfs/node`; if `npm ls @humanfs/node` still shows 0.16.7, add `"overrides": {"@humanfs/node": "^0.16.8"}` to `package.json` and run `npm install`.

### GHSA-w5vr-8v7q-w6rv: baseline-browser-mapping (Moderate)
<!-- securitybot-id: GHSA-w5vr-8v7q-w6rv|npm|baseline-browser-mapping -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-w5vr-8v7q-w6rv](https://github.com/advisories/GHSA-w5vr-8v7q-w6rv)
- CVE: CVE-2026-45819
- Severity: Moderate
- CISA known-exploited: No
- Summary: baseline-browser-mapping process termination on invalid input causes denial of service
- Package: `baseline-browser-mapping` (npm)
- Affected versions: >= 2.0.0, < 2.11.0
- Installed 2.10.17 in `package-lock.json`. Fixed in 2.11.0. Patch: Transitive dependency. Run `npm update baseline-browser-mapping`; if `npm ls baseline-browser-mapping` still shows 2.10.17, add `"overrides": {"baseline-browser-mapping": "^2.11.0"}` to `package.json` and run `npm install`.

### GHSA-jxxr-4gwj-5jf2: brace-expansion (Moderate)
<!-- securitybot-id: GHSA-jxxr-4gwj-5jf2|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-jxxr-4gwj-5jf2](https://github.com/advisories/GHSA-jxxr-4gwj-5jf2)
- CVE: CVE-2026-45149
- Severity: Moderate
- CISA known-exploited: No
- Summary: brace-expansion: Large numeric range defeats documented `max` DoS protection
- Package: `brace-expansion` (npm)
- Affected versions: >= 5.0.0, < 5.0.6
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.6. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.6"}` to `package.json` and run `npm install`.

### GHSA-q2hr-2g5m-vwhr: brace-expansion (Moderate)
<!-- securitybot-id: GHSA-q2hr-2g5m-vwhr|npm|brace-expansion -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-q2hr-2g5m-vwhr](https://github.com/advisories/GHSA-q2hr-2g5m-vwhr)
- CVE: CVE-2026-102277
- Severity: Moderate
- CISA known-exploited: No
- Summary: brace-expansion: Quadratic-time expansion of the `{a},b}` rewrite causes CPU denial of service
- Package: `brace-expansion` (npm)
- Affected versions: < 1.1.21; >= 2.0.0, < 2.1.7; >= 3.0.0, < 3.0.9; >= 4.0.0, < 5.0.12
- Installed 1.1.13 in `package-lock.json`. Fixed in 1.1.21. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 1.1.13, add `"overrides": {"brace-expansion": "^1.1.21"}` to `package.json` and run `npm install`.
- Installed 5.0.5 in `package-lock.json`. Fixed in 5.0.12. Patch: Transitive dependency. Run `npm update brace-expansion`; if `npm ls brace-expansion` still shows 5.0.5, add `"overrides": {"brace-expansion": "^5.0.12"}` to `package.json` and run `npm install`.

### GHSA-h67p-54hq-rp68: js-yaml (Moderate)
<!-- securitybot-id: GHSA-h67p-54hq-rp68|npm|js-yaml -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-h67p-54hq-rp68](https://github.com/advisories/GHSA-h67p-54hq-rp68)
- CVE: CVE-2026-53550
- Severity: Moderate
- CISA known-exploited: No
- Summary: JS-YAML: Quadratic-complexity DoS in merge key handling via repeated aliases
- Package: `js-yaml` (npm)
- Affected versions: < 3.15.0; >= 4.0.0, < 4.2.0
- Installed 4.1.1 in `package-lock.json`. Fixed in 4.2.0. Patch: Transitive dependency. Run `npm update js-yaml`; if `npm ls js-yaml` still shows 4.1.1, add `"overrides": {"js-yaml": "^4.2.0"}` to `package.json` and run `npm install`.

### GHSA-4633-3j49-mh5q: next (Moderate)
<!-- securitybot-id: GHSA-4633-3j49-mh5q|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-4633-3j49-mh5q](https://github.com/advisories/GHSA-4633-3j49-mh5q)
- CVE: CVE-2026-64647
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js: Cache confusion of response bodies for requests with bodies containing invalid UTF-8 byte sequences
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-4c39-4ccg-62r3: next (Moderate)
<!-- securitybot-id: GHSA-4c39-4ccg-62r3|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-4c39-4ccg-62r3](https://github.com/advisories/GHSA-4c39-4ccg-62r3)
- CVE: CVE-2026-64646
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js: Unbounded Server Action payload in Edge runtime
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-4jqv-mc3x-m676: next (Moderate)
<!-- securitybot-id: GHSA-4jqv-mc3x-m676|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-4jqv-mc3x-m676](https://github.com/advisories/GHSA-4jqv-mc3x-m676)
- CVE: CVE-2026-94543
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js has cache poisoning of SSG and ISR pages in self-hosted applications
- Package: `next` (npm)
- Affected versions: >= 15.0.0, < 15.5.27; >= 16.0.0, < 16.3.8
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.8. Patch: `npm install next@16.3.8`

### GHSA-68g3-v927-f742: next (Moderate)
<!-- securitybot-id: GHSA-68g3-v927-f742|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-68g3-v927-f742](https://github.com/advisories/GHSA-68g3-v927-f742)
- CVE: CVE-2026-64648
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js: Cache confusion of response bodies for requests with bodies
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-955p-x3mx-jcvp: next (Moderate)
<!-- securitybot-id: GHSA-955p-x3mx-jcvp|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-955p-x3mx-jcvp](https://github.com/advisories/GHSA-955p-x3mx-jcvp)
- CVE: CVE-2026-64643
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js: Unauthenticated disclosure of internal Server Function endpoints
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-f87g-xv8r-7p7x: next (Moderate)
<!-- securitybot-id: GHSA-f87g-xv8r-7p7x|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-f87g-xv8r-7p7x](https://github.com/advisories/GHSA-f87g-xv8r-7p7x)
- CVE: CVE-2026-94485
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js has information disclosure in App Router metadata image routes via dynamicParams bypass
- Package: `next` (npm)
- Affected versions: >= 16.0.0, < 16.3.8
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.8. Patch: `npm install next@16.3.8`

### GHSA-ffhc-5mcf-pf4q: next (Moderate)
<!-- securitybot-id: GHSA-ffhc-5mcf-pf4q|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-ffhc-5mcf-pf4q](https://github.com/advisories/GHSA-ffhc-5mcf-pf4q)
- CVE: CVE-2026-44581
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js vulnerable to cross-site scripting in App Router applications using CSP nonces
- Package: `next` (npm)
- Affected versions: >= 13.4.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-gx5p-jg67-6x7h: next (Moderate)
<!-- securitybot-id: GHSA-gx5p-jg67-6x7h|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-gx5p-jg67-6x7h](https://github.com/advisories/GHSA-gx5p-jg67-6x7h)
- CVE: CVE-2026-44580
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js has cross-site scripting in beforeInteractive scripts with untrusted input
- Package: `next` (npm)
- Affected versions: >= 13.0.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-h64f-5h5j-jqjh: next (Moderate)
<!-- securitybot-id: GHSA-h64f-5h5j-jqjh|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-h64f-5h5j-jqjh](https://github.com/advisories/GHSA-h64f-5h5j-jqjh)
- CVE: CVE-2026-44577
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js has a Denial of Service in the Image Optimization API
- Package: `next` (npm)
- Affected versions: >= 10.0.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-mcj8-r9mp-w47p: next (Moderate)
<!-- securitybot-id: GHSA-mcj8-r9mp-w47p|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-mcj8-r9mp-w47p](https://github.com/advisories/GHSA-mcj8-r9mp-w47p)
- CVE: CVE-2026-94484
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js has cache poisoning in SSG/ISR rendering that leads to cross-user content substitution and persistent denial of service
- Package: `next` (npm)
- Affected versions: >= 15.0.0, < 15.5.27; >= 16.0.0, < 16.3.8
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.8. Patch: `npm install next@16.3.8`

### GHSA-q8wf-6r8g-63ch: next (Moderate)
<!-- securitybot-id: GHSA-q8wf-6r8g-63ch|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-q8wf-6r8g-63ch](https://github.com/advisories/GHSA-q8wf-6r8g-63ch)
- CVE: CVE-2026-64644
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js: Denial of Service in the Image Optimization API using SVGs
- Package: `next` (npm)
- Affected versions: >= 15.5.0, < 15.5.21; >= 16.0.0, < 16.2.11
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.11. Patch: `npm install next@16.2.11`

### GHSA-wfc6-r584-vfw7: next (Moderate)
<!-- securitybot-id: GHSA-wfc6-r584-vfw7|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-wfc6-r584-vfw7](https://github.com/advisories/GHSA-wfc6-r584-vfw7)
- CVE: CVE-2026-44576
- Severity: Moderate
- CISA known-exploited: No
- Summary: Next.js vulnerable to cache poisoning in React Server Component responses
- Package: `next` (npm)
- Affected versions: >= 14.2.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-fxqj-rqcc-2cmp: postcss (Moderate)
<!-- securitybot-id: GHSA-fxqj-rqcc-2cmp|npm|postcss -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-fxqj-rqcc-2cmp](https://github.com/advisories/GHSA-fxqj-rqcc-2cmp)
- CVE: CVE-2026-69153
- Severity: Moderate
- CISA known-exploited: No
- Summary: PostCSS: incomplete fix of GHSA-6g55-p6wh-862q — attacker-controlled sourceMappingURL reads arbitrary .map files when `from` is unset
- Package: `postcss` (npm)
- Affected versions: < 8.5.23
- Installed 8.4.31 in `package-lock.json`. Fixed in 8.5.23. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.4.31, add `"overrides": {"postcss": "^8.5.23"}` to `package.json` and run `npm install`.
- Installed 8.5.9 in `package-lock.json`. Fixed in 8.5.23. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.5.9, add `"overrides": {"postcss": "^8.5.23"}` to `package.json` and run `npm install`.

### GHSA-qx2v-qp2m-jg93: postcss (Moderate)
<!-- securitybot-id: GHSA-qx2v-qp2m-jg93|npm|postcss -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-qx2v-qp2m-jg93](https://github.com/advisories/GHSA-qx2v-qp2m-jg93)
- CVE: CVE-2026-41305
- Severity: Moderate
- CISA known-exploited: No
- Summary: PostCSS has XSS via Unescaped </style> in its CSS Stringify Output
- Package: `postcss` (npm)
- Affected versions: < 8.5.10
- Installed 8.4.31 in `package-lock.json`. Fixed in 8.5.10. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.4.31, add `"overrides": {"postcss": "^8.5.10"}` to `package.json` and run `npm install`.
- Installed 8.5.9 in `package-lock.json`. Fixed in 8.5.10. Patch: Transitive dependency. Run `npm update postcss`; if `npm ls postcss` still shows 8.5.9, add `"overrides": {"postcss": "^8.5.10"}` to `package.json` and run `npm install`.

### GHSA-w5hq-g745-h8pq: uuid (Moderate)
<!-- securitybot-id: GHSA-w5hq-g745-h8pq|npm|uuid -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-w5hq-g745-h8pq](https://github.com/advisories/GHSA-w5hq-g745-h8pq)
- CVE: CVE-2026-41907, CVE-2026-41988
- Severity: Moderate
- CISA known-exploited: No
- Summary: uuid: Missing buffer bounds check in v3/v5/v6 when buf is provided
- Package: `uuid` (npm)
- Affected versions: < 11.1.1; >= 12.0.0, < 12.0.1; >= 13.0.0, < 13.0.1
- Installed 13.0.0 in `package-lock.json`. Fixed in 13.0.1. Patch: `npm install uuid@13.0.1`

### GHSA-58qx-3vcg-4xpx: ws (Moderate)
<!-- securitybot-id: GHSA-58qx-3vcg-4xpx|npm|ws -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-58qx-3vcg-4xpx](https://github.com/advisories/GHSA-58qx-3vcg-4xpx)
- CVE: CVE-2026-45736
- Severity: Moderate
- CISA known-exploited: No
- Summary: ws: Uninitialized memory disclosure
- Package: `ws` (npm)
- Affected versions: >= 8.0.0, < 8.20.1
- Installed 8.20.0 in `package-lock.json`. Fixed in 8.20.1. Patch: Transitive dependency. Run `npm update ws`; if `npm ls ws` still shows 8.20.0, add `"overrides": {"ws": "^8.20.1"}` to `package.json` and run `npm install`.

### GHSA-4x5r-pxfx-6jf8: @babel/core (Low)
<!-- securitybot-id: GHSA-4x5r-pxfx-6jf8|npm|@babel/core -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-4x5r-pxfx-6jf8](https://github.com/advisories/GHSA-4x5r-pxfx-6jf8)
- CVE: CVE-2026-49356
- Severity: Low
- CISA known-exploited: No
- Summary: @babel/core: Arbitrary File Read via sourceMappingURL Comment
- Package: `@babel/core` (npm)
- Affected versions: < 7.29.6; >= 8.0.0-alpha.0, < 8.0.0-rc.6
- Installed 7.29.0 in `package-lock.json`. Fixed in 7.29.6. Patch: Transitive dependency. Run `npm update @babel/core`; if `npm ls @babel/core` still shows 7.29.0, add `"overrides": {"@babel/core": "^7.29.6"}` to `package.json` and run `npm install`.

### GHSA-39w2-rjm5-chcv: next (Low)
<!-- securitybot-id: GHSA-39w2-rjm5-chcv|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-39w2-rjm5-chcv](https://github.com/advisories/GHSA-39w2-rjm5-chcv)
- CVE: CVE-2026-94486
- Severity: Low
- CISA known-exploited: No
- Summary: Next.js has information disclosure in development server's Model Context Protocol endpoint
- Package: `next` (npm)
- Affected versions: >= 16.0.0, < 16.3.8
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.3.8. Patch: `npm install next@16.3.8`

### GHSA-3g8h-86w9-wvmq: next (Low)
<!-- securitybot-id: GHSA-3g8h-86w9-wvmq|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-3g8h-86w9-wvmq](https://github.com/advisories/GHSA-3g8h-86w9-wvmq)
- CVE: CVE-2026-44572
- Severity: Low
- CISA known-exploited: No
- Summary: Next.js's Middleware / Proxy redirects can be cache-poisoned
- Package: `next` (npm)
- Affected versions: >= 12.2.0, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`

### GHSA-vfv6-92ff-j949: next (Low)
<!-- securitybot-id: GHSA-vfv6-92ff-j949|npm|next -->
- Status: Resolved (verified 2026-10-27 CDT: the default branch no longer resolves an affected version)
- Advisory: [GHSA-vfv6-92ff-j949](https://github.com/advisories/GHSA-vfv6-92ff-j949)
- CVE: CVE-2026-44582
- Severity: Low
- CISA known-exploited: No
- Summary: Next.js vulnerable to cache poisoning via collisions in React Server Component cache-busting
- Package: `next` (npm)
- Affected versions: >= 13.4.6, < 15.5.16; >= 16.0.0, < 16.2.5
- Installed 16.2.3 in `package-lock.json`. Fixed in 16.2.5. Patch: `npm install next@16.2.5`
