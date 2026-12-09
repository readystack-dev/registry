# Provenance — Distribution Registry (`v3.1.3-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/distribution/distribution
- Revision built: `v3.1.3` (commit `a25b4b887db66da3a0e7d07c7b297a3a6153dadf`)
- Source tree: `aa0672c3492f4945e759892e841f836c28354ac73cdf5ed233ff5c0e046eec4e` over 4622 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796793869` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/registry:v3.1.3-CE-ubuntu24.04-r2` — index digest `sha256:91010afdd4881ba2b3aed949985f74904ff172ec887e3d586f218f362ddabb13` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:4531100833ad5c095680134f85ab538c977297438088a2ae327b1c67912a1d35` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/registry:v3.1.3-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 29 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 7, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-registry-v3.1.3-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-registry-v3.1.3-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/registry/trail/v3.1.3-CE-ubuntu24.04-r2.

