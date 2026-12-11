# npm Audit Disposition

This document records the current npm audit disposition for the contract build,
test, and deployment toolchain. It is not final mainnet approval.

## Scope

- `package.json`
- `package-lock.json`
- Hardhat compile and Solidity tests
- TypeScript deployment and LayerZero configuration scripts

## Current Gate

```bash
npm run check:npm-audit-disposition
npm run check:security-review
make security-check
```

`npm run check:npm-audit-disposition` runs `npm audit --audit-level=moderate
--json` and requires:

- zero critical findings
- every high or moderate finding to be present in the recorded disposition set
- each recorded disposition to retain its expected severity
- every recorded disposition to match a current high or moderate finding

When a finding disappears or drops to low/info, the gate fails and names the
stale entry. Remove that entry from `allowedOpenFindings` in
[the checker](../../contracts/scripts/npm-audit-disposition.ts) and update this
disposition record in the same change. Dependency upgrades must not leave unused
exceptions behind.

`make security-check` runs the security review document gate, npm audit
disposition gate, and `govulncheck`.

The 2026-12-11 audit on a clean install reported 24 high, two moderate, and
15 low package findings. Updating the existing `undici` override to `7.30.1`
and the `ws` override to `8.23.0` resolves the new findings in those packages
and removes their high and moderate findings from dependent packages.
The resulting audit reports 17 high, zero moderate, zero critical, and
20 low findings. See [the undici 7.30.1 release](https://github.com/nodejs/undici/releases/tag/v7.30.1)
and [the ws advisory](https://github.com/advisories/GHSA-37g9-w4hg-h9qr).

The 2026-10-22 Hardhat group update refreshes the transitive `follow-redirects`
lockfile entry from `1.16.0` to `1.16.1`, within the existing Axios dependency
range. This fixes GHSA-q3jh-wrc6-jgq8 (array-form headers bypass credential
stripping on cross-origin redirects) and GHSA-8r9p-f939-6h3c (incomplete regex
escaping for custom sensitive headers). No override or audit exception is added.
The audit disposition gate passes with five high findings and 26 total, down
from six high and 27 total before the refresh; zero critical or moderate
findings remain. The five existing high dispositions are unchanged.

The 2026-10-13 audit after the scoped chokidar override had five high, zero
moderate, zero critical, and 21 low findings (26 total), down from ten high
and 18 low (28 total) immediately before the override. All five remaining
dispositions match current findings; no exception was added or broadened.

The `hardhat-deploy` override pins only its `chokidar` dependency to `4.0.3`,
replacing `3.6.0` and removing `braces` plus the unused glob-matching dependency
chain. This removes GHSA-vfj7-8cjw-p6xm (deeply nested brace patterns can exhaust
the stack); the published `braces` version `3.0.3` has no patched successor at
this snapshot. The inherited high findings in `hardhat-deploy`,
`@layerzerolabs/lz-evm-protocol-v2`, and `@layerzerolabs/lz-evm-v1-0.7` drop back
to low. The `braces` and `chokidar` findings disappear.

Chokidar 4 retains CommonJS loading but removes glob support. The pinned
`hardhat-deploy` watcher passes source and deployment directory paths with a
RegExp dotfile exclusion, rather than glob patterns. The repository uses
Hardhat 3 with Ignition and does not register the inherited `hardhat-deploy`
plugin. Hardhat's own `chokidar` remains `5.0.0`; all direct dependency versions
and Solidity source packages are unchanged. Reassess the override if the
inherited plugin or its watch inputs change.

The `undici` override pins both Hardhat dependency paths to `7.30.0`, replacing
`@actions/http-client`'s nested `5.29.0` with the version already used by
Hardhat utilities. The lockfile removes that nested copy and its unused
`@fastify/busboy` dependency. The `undici` and inherited `@actions/http-client`
findings are resolved; their audit exceptions have been removed.

## ABI source migration audit evidence

The 2026-09-21 `npm audit --json` snapshots before and after removal used the
same registry and unchanged remaining direct dependency versions:

| Severity | Before | After |
| --- | ---: | ---: |
| Critical | 0 | 0 |
| High | 6 | 5 |
| Moderate | 3 | 0 |
| Low | 25 | 24 |
| Total | 34 | 29 |

Audit dependency totals fell from 497 to 321. Counts describe npm package-level
findings, including inherited findings, not unique advisories. The older 43-item
snapshot is superseded; it is not the migration baseline.

## Remediation Applied

- Removed direct `@chainlink/contracts = 1.5.0` and `@uniswap/v3-core = 1.0.1`
  source dependencies and their unreferenced transitive dependencies.
- The complete ABI arrays, source hashes, extraction details, and interface-specific
  MIT / GPL-2.0-or-later licenses are retained in
  [the local ABI source directory](../../contracts/vendor/abis/README.md).
- Generation and checks verify saved-file SHA-256 locally; they do not download
  ABI sources. All four generated Go pricing ABI files remain byte-identical.
- `npm ci` verifies the updated lockfile. Both removed packages are absent from
  the dependency tree; LayerZero's `@chainlink/contracts-ccip` remains installed.
- All other direct dependency versions and overrides remain unchanged, including
  Hardhat 3.16.0, toolbox 5.0.7, Ignition core 3.1.9, OpenZeppelin 5.6.1,
  and the pinned LayerZero versions. Existing overrides remain axios 1.20.0,
  elliptic 6.6.1, undici 6.28.1, ws 8.21.0, js-yaml 4.3.2, adm-zip 0.6.1.

The findings for `@chainlink/contracts`, `@arbitrum/nitro-contracts`,
`@offchainlabs/upgrade-executor`, `tmp`, and `patch-package` disappeared with
this removal. At the migration snapshot, the high/moderate disposition map
contained only the five LayerZero/CCIP-related high findings below.
Obsolete high/moderate exceptions for retained
Hardhat/Ignition tooling and other packages were also removed based on the
current audit; no exemption was added or broadened. Hardhat/Ignition packages
with remaining low findings are still recorded below.

## Remaining High Findings

| Package | Affected source | Disposition |
| --- | --- | --- |
| `@chainlink/contracts-ccip` | LayerZero transitive dependency | Open. Retain required CCIP interfaces; do not auto-downgrade LayerZero. |
| `@layerzerolabs/lz-evm-messagelib-v2` | Direct pinned LayerZero package | Open. Required messaging interfaces; inherits CCIP findings. |
| `@layerzerolabs/lz-evm-oapp-v2` | Direct pinned LayerZero package | Open. Required OFT base contracts; inherits messaging findings. |
| `@openzeppelin/contracts` | CCIP nested dependency and `@openzeppelin/contracts-v0.7` alias | Open. Legacy copies remain; the project's direct 5.6.1 copy is not flagged. |
| `@openzeppelin/contracts-upgradeable` | CCIP's `@openzeppelin/contracts-upgradeable-4.7.3` alias | Open. Project contracts do not import upgradeable contracts. |
| `zod` | [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) | Open. Hardhat uses Zod 3 APIs, including `ZodError.errors`. The advisory lists a fix in Zod 4.6.6. Upgrade when the Hardhat toolchain supports the patched major version. |
| `hardhat`, `@nomicfoundation/hardhat-zod-utils`, `@nomicfoundation/hardhat-keystore`, `@nomicfoundation/hardhat-node-test-runner`, `@nomicfoundation/hardhat-verify` | Direct or indirect Zod dependency | Open. Inherit the Zod finding. |
| `@nomicfoundation/hardhat-ignition`, `@nomicfoundation/hardhat-ignition-viem`, `@nomicfoundation/hardhat-network-helpers`, `@nomicfoundation/hardhat-toolbox-viem`, `@nomicfoundation/hardhat-viem`, `@nomicfoundation/hardhat-viem-assertions` | Hardhat and plugin dependencies | Open. Inherit the Zod finding. |

## Remaining Moderate and Low Findings

There are no current moderate findings or dispositions. The inherited
`@actions/http-client` finding was resolved by the undici override.

The ABI migration snapshot had no moderate package-level findings. Its 24 low
findings were in the Ethers v5 / elliptic dependency graph, Optimism contracts
and core-utils, LayerZero protocol/v1 packages, hardhat-deploy/zksync-ethers,
and retained Hardhat Ignition, Ignition-Viem, toolbox, and verify packages.
The 2026-12-11 snapshot has 20 low findings. They are not represented as
high/moderate exceptions. This document grants no mainnet approval for them. The Go worker embeds the generated ABI and has no
Node.js runtime dependency.

## Release Decision

- Critical npm findings are closed for the current dependency graph.
- High and moderate findings remain open release-readiness items.
- Do not apply npm's suggested LayerZero downgrade automatically; the project
  relies on the currently pinned package interfaces.
- Mainnet readiness requires one of:
  - compatible updates to the affected dependency graph that clear these advisories
  - an explicit security approval accepting the remaining transitive toolchain
    exposure for the planned release

## Verification

```bash
npm run check:npm-audit-disposition
npm run check:security-review
make security-check
make check
git diff --check
```

The 2026-10-13 chokidar remediation passed clean `npm ci`, CommonJS directory
watcher checks for source and deployment paths, the audit disposition gate,
and `make check` (61 Solidity tests and 271 script tests). Regression cases
reject reintroduced high/moderate findings for all five reported packages.
The initial `make security-check` run failed at `govulncheck` with nine
reachable Go 1.27.1 standard-library findings. The accompanying Go 1.27.2
minimum-version, CI, and Docker builder update resolves those findings;
`make security-check` now passes. Three findings remain in required modules
that the code does not appear to call. The Go 1.27.2 update also passed
`make check`, `make test-integration` (including recovery race tests), and
`make docker-smoke`. These are local checks, not remote CI or deployment
evidence. See [security review](security-review.md#current-status).

The ABI migration passed a clean `npm ci`, the five table-driven local-source hash
cases (valid, tampered, missing file, missing hash, invalid hash), pricing ABI
generation/check, Go pricing tests, `make check`, `make security-check`, and
`git diff --check`. The full gate included 61 Solidity tests and 245 script tests.
No database/KMS integration, container smoke, deployment, commit, or push was
part of this ABI-only change.

All pricing output files were compared byte for byte against a copy taken
before migration. The following SHA-256 values are identical before and after:

| File under `go/internal/pricing/abis` | SHA-256 (before = after) |
| --- | --- |
| `chainlink_aggregator_v3.json` | `72b79d4d834322a799fbf399f52052edd4870f883448a728c9833d8382423b74` |
| `erc20_metadata.json` | `532593ecc4a3664731a6ca49ce18982e48ddaa768bdf49896549b5ebc345ab65` |
| `price_snapshot.json` | `942fb043a044f9181da0e9583181c22b3a48bf370a53a6d1e23d373f3ec56b6f` |
| `uniswap_v3_pool.json` | `c133837cdfe1e8e37d4231984cd9e181755bf4efb1f13e57d6e677ff619e74c2` |
