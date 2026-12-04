# Provenance — Distribution Registry (`v3.1.3-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/distribution/distribution
- Revision built: `v3.1.3` (commit `a25b4b887db66da3a0e7d07c7b297a3a6153dadf`)
- Source tree: `aa0672c3492f4945e759892e841f836c28354ac73cdf5ed233ff5c0e046eec4e` over 4622 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796329703` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/registry:v3.1.3-CE-ubuntu24.04-r1` — index digest `sha256:9b9b625fc52365a08c7503b7412b858bb628aa23958162381e32612fb31c68eb` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:3e03198249a46d546600648e0de774395a20e4eaa97ad6d3214b2605c9552e59` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/registry:v3.1.3-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 29 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 7, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-registry-v3.1.3-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-registry-v3.1.3-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/registry/trail/v3.1.3-CE-ubuntu24.04-r1.

