# Dependency and image CVE remediation

## Trigger

A scan reported critical, actively exploited CVEs in several published images.

## Root cause

- The tunnel images and `git-sync` used `alpine:3.19`, which is end of life.
- Images are only rebuilt when their own directory changes, so base image fixes
  never reached images nobody touched.
- Debian images installed packages without upgrading those already in the base.
- NuGet and npm versions had not been refreshed.

## Fix

- Alpine images moved to 3.24 and run `apk upgrade`; Debian images run `apt-get upgrade`.
- `churros-ui` runs `apk upgrade` on the nginx base; its builder moved to Node 22.
- `vllm-openai` no longer built from the current upstream `latest` (GID 999 taken,
  `flashinfer` moved to Python 3.14). Both fixed; the `cuda*` packages are held at
  upstream's versions. Republishing moves vLLM from 0.30.0 to 0.36.0.
- `python-torch-nvidia` also upgrades the base image's Python packages.
- Python images upgrade pip (system and venv) and move to Streamlit 1.69.0, which
  allows Pillow 13.
- `PerSourcePenalties` is off, in `sshd_config` and on the `sshd` command line (a
  persisted `/etc/ssh` keeps the old config). OpenSSH 9.8 turned this on by
  default, and tunnel clients behind one NAT would be refused together. The cost is less brute-force throttling
  on a public-key-only server.
- NuGet: latest within each major, plus majors that a CVE required: Scriban 7,
  SSH.NET 2026, YamlDotNet 18, Aspire 13 (AppHost, not shipped). OpenIddict is
  held at 7.6.0 because 7.7+ requires Quartz 4 on .NET 10.
- npm: in-range updates, i18next 26, nx 22.7.12, rolldown-vite 7.3.1, and
  security overrides in `pnpm-workspace.yaml`. `pnpm-lock.yaml` was resolved with a
  7-day minimum release age; the UI image build does not use that lockfile.

## Results (Trivy, linux/amd64, total findings; "fixable" has a released fix)

| Image | Before (fixable) | After (fixable) |
| --- | --- | --- |
| churros-tunnel | 24 (24) | 0 |
| churrun-tunnel | 16 (16) | 0 |
| churros-ui | 119 (119) | 0 |
| git-sync | 17 (17) | 0 |
| ttyd | 96 (96) | 0 |
| churros-api | 241 (197) | 44 (0) |
| churrun-kubernetes | 165 (124) | 40 (0) |
| churros-tunnel-proxy | 329 (289) | 40 (0) |
| file-browser | 693 (240) | 497 (44) |
| python-streamlit | 11649 (8690) | 2962 (3) |
| python-streamlit-x11 | 13391 (9654) | 3740 (3) |
| code-server | 10336 (8137) | 2226 (27) |
| document-converter | 1773 (843) | 933 (3) |
| python-torch-nvidia | 12547 (9791) | 2797 (41) |
| vllm-openai | 9360 (6577) | 2812 (44) |

## Remaining

- `churros-ui`: the npm tree the image resolves still has 9 advisories, one high
  (`dompurify` via `monaco-editor`, which loads from a CDN and is not bundled).
  The Trivy 0 covers OS packages, not the JavaScript compiled into the bundle.
- Unfixed distro CVEs in the Debian and Ubuntu bases.
- `file-browser`: Go modules inside the upstream binary (latest release). The
  Trixie migration is left for its own change.
- `code-server`: Node modules bundled by upstream.
- pip vendors an old `setuptools`.
- `ttyd` 1.7.7 is the latest release; its static libraries are not scannable.
- npm: `glob`, `minimatch`, `katex` need majors their parents do not accept yet.

## Follow-ups

- `python-torch-nvidia` and `vllm-openai` were not run on a GPU.
- `vllm-openai` builds `FROM vllm/vllm-openai:latest`; pin a tag to avoid drift.
- `churros-ui` builds from `apps/ui`, which has no lockfile, so `npm install`
  resolves versions at build time and ignores `pnpm-lock.yaml`.
- vLLM moves from CUDA 13.0 to 13.2; check node NVIDIA driver versions.
- Publish uses the GitHub Actions layer cache, so a later release can reuse a
  stale `apt-get`/`apk` layer. Consider a scheduled no-cache rebuild.

## Verification

- `pnpm nx run-many -t lint test build`: 60 tests pass, 0 lint errors.
- Reverse tunnel end to end, including old client/new server and the reverse;
  an unregistered port is refused; also run on a persisted `/etc/ssh`.
- SSH.NET 2026 connects to the new tunnel server with an app-generated key.
- AppHost builds and tests pass on the .NET 10.0.405 SDK.
- All shipped templates render, patch and deserialize with `KubernetesYaml`
  identically before and after the upgrades.
- New API starts on a database created by the published image (0 pending migrations).
- UI checked in a browser against the new API (mock OIDC). Charts, chat, the
  LLM playground, a real OIDC login/token exchange, a running AppHost and a real
  cluster deployment were not exercised.
