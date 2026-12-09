# checksum-signing-probe

## Probe metadata

| Field              | Value                                      |
|--------------------|--------------------------------------------|
| PM                 | Bundler                                    |
| Pattern catalog    | `version-pm-bundler-checksums-mldsa-4.1`  |
| Probe side         | B (Bundler 4.1.2 / RubyGems 4.1.2)        |
| Feature exercised  | `checksum_signing` — ML-DSA-65 signatures  |
| Bundler version    | 4.1.2 (`BUNDLED WITH`)                     |
| Ruby version       | 3.3.5 (`RUBY VERSION`)                     |
| Ruby constraint    | `>= 3.2` (Gemfile)                         |
| Schema version     | 1.2 (pm_version_under_test present)        |
| Generated          | 2026-12-09                                 |

## Feature exercised

RubyGems 4.1.2 changes `DEFAULT_KEY_ALGORITHM` from RSA to
**ML-DSA-65** (a post-quantum lattice-based scheme) and adds
**compact-index checksum verification** of cached `.gem` files
before installation. This probe carries a `CHECKSUMS` block in
the lockfile — a Bundler 2.5+ feature — with real `sha256=`
digests from rubygems.org. It targets the scenario where the
Mend Unified Agent reads compact-index entries carrying ML-DSA-65
signatures and must correctly resolve gem identities without
treating the algorithm change as an error.

## Sibling probe (Probe A)

This is Probe B of a paired version-variation probe:

- **Probe A** — Bundler 2.5.x / RubyGems 3.5.x. Same gem set.
  Lockfile has CHECKSUMS but compact-index entries carry RSA
  signatures. `pm_version_under_test = "2.5.6"`.
- **Probe B** (this probe) — Bundler 4.1.2 / RubyGems 4.1.2.
  Compact-index entries now carry ML-DSA-65 signatures.
  `pm_version_under_test = "4.1.2"`.

Probe A has not been generated in this run. Generate it using
the `version-pm-bundler-checksums-mldsa-4.1` pattern and the
`bundler@2.5.x` pin before comparing results.

## Dependency layout

### `default` group (3 gems)

| Gem    | Version | sha256 (compact index)                             |
|--------|---------|-----------------------------------------------------|
| json   | 3.2.0   | `4a4e222a9ee6ffb296ab3171b6b39d85fec83afc4e7b57eee17edf68c74aec87` |
| rake   | 13.4.2  | `cb825b2bd5f1f8e91ca37bddb4b9aaf345551b4731da62949be002fa89283701` |
| rexml  | 3.4.6   | `258473526af7df4e357fab235c778de0eec86c8914ca6e3ea494a72295c48a10` |

### `test` group (2 direct + 3 transitives)

| Gem           | Version  | Direct? | sha256                                              |
|---------------|----------|---------|-----------------------------------------------------|
| minitest      | 6.1.0    | yes     | `ff373595aa8888631e8a5463986a76b3845346ae6d7fa46e139c1633d418076e` |
| rspec-core    | 3.13.7   | yes     | `c64ff16d9788119805cbc6a3f4b6d87cc22417c2d25976a3330de136896b5469` |
| drb           | 2.3.0    | no      | `f9565086a6f73af41499c3ccc051dc5211a8e085816eaae61802105cb42e6118` |
| prism         | 2.2.0    | no      | `34e8bfae4d247e14d24e21b3db8486745d3e6683582d5103ceff6372f674d1c1` |
| rspec-support | 3.13.8   | no      | `e4160030309b7e3e9d9863dfe720a35dfcc577162f5402cd68fc8c5258a0ffd6` |

Transitive chain:
- minitest 6.1.0 -> drb (~> 2.0) -> drb 2.3.0
- minitest 6.1.0 -> prism (>= 1.5, < 3) -> prism 2.2.0
- rspec-core 3.13.7 -> rspec-support (~> 3.13.0) -> rspec-support 3.13.8

## Expected detection behavior

UA must:
1. Parse the `CHECKSUMS` block and populate `hashes[]` for all 8
   gems with `sha256=<digest>` values from the lockfile.
2. Identify all 8 gems with correct versions and
   `source: registry` from `https://rubygems.org/`.
3. Assign `group: "default"` for json/rake/rexml and
   `group: "test"` for the remaining 5 gems.
4. Not reject the probe because compact-index entries carry
   ML-DSA-65 signatures in RubyGems 4.1.2.
5. Record `BUNDLED WITH 4.1.2` for downstream diagnostics.

## Known UA failure modes (from resolver knowledge)

- UA rejects the compact-index payload because it encounters an
  ML-DSA-65 signature it cannot parse, leaving the dep tree
  incomplete or empty.
- UA ignores the `CHECKSUMS` section and emits an empty `hashes[]`
  even though valid SHA-256 digests are present.
- UA reads `BUNDLED WITH 4.1.2` and applies an incorrect resolution
  strategy, producing a different gem set.
- UA conflates Probe A and B, reporting identical `hashes[]` even
  though gem versions (and thus SHA-256 values) may differ.

Note: the resolver file for Ruby (UA integration branch) does not
document ML-DSA-65 or Bundler 4.x support explicitly. This probe
is therefore **exploratory** — the comparator should flag any
divergence from `expected-tree.json` for manual review rather than
treating it as a known regression.

## Mend config

**Bucket A** — `ruby-bundler` has no dynamic version detection.
Every probe ships `.whitesource` pinning both tool keys:

```json
{
  "scanSettings": {
    "configMode": "AUTO",
    "versioning": {
      "bundler": "4.1.2",
      "ruby": "3.3.5"
    }
  }
}
```

- `bundler` pin sourced from `BUNDLED WITH` in `Gemfile.lock`.
- `ruby` pin sourced from `RUBY VERSION` in `Gemfile.lock`
  (`ruby 3.3.5p0`, suffix dropped).
- `configMode` is `"AUTO"` — no `whitesource.config` ships with
  this probe.

No additional dimensions (branch routing, project token,
suppression scoping) are required by this pattern.
