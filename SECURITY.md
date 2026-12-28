# Security policy

## Supported versions

While zenget is at `0.x`, only the latest published release receives security
fixes. Older versions get no backports: upgrade to the latest release.

## Reporting a vulnerability

Report vulnerabilities privately with GitHub's
[**Report a vulnerability**](https://github.com/tyutyutyu/zenget/security/advisories/new)
button, also available on the repository's **Security** tab.

**Do not open a public issue, pull request, or discussion** about a suspected
vulnerability.

Please include the affected version, your operating system and architecture,
steps to reproduce, and the impact you expect. Remove tokens and other secrets
from logs and examples.

## Response targets

zenget is maintained by a single volunteer. On a best-effort basis, I aim to
acknowledge a report within 7 days and to share an initial assessment within 14
days. Fix timelines depend on severity and complexity; these are targets, not
guarantees. I will keep you informed of progress and credit you in the advisory
unless you prefer to remain anonymous.

## Disclosure and fixes

1. The fix is prepared privately in a GitHub Security Advisory.
2. It ships in a new patch release, whose release notes have a "Security"
   section.
3. The advisory is then published. A CVE is requested through GitHub when
   warranted.

Please keep the details private until the advisory is published.

## Scope

In scope:

- the zenget CLI source code in this repository;
- zenget's own release artifacts: the archives, `checksums.txt`, and their
  build attestations.

A flaw in how zenget downloads, verifies, extracts, installs, or runs content is
in scope, even if a malicious upstream release or recipe is needed to trigger
it.

Out of scope:

- vulnerabilities in the third-party binaries that zenget installs, or in
  upstream release assets: report them to the upstream project;
- the content of recipes in
  [`zenget-registry`](https://github.com/tyutyutyu/zenget-registry): report
  problems to that repository or to the upstream project.

## Security guarantees and limits

The linked sections are the reference for each feature.

- **Checksums.** When zenget downloads a release asset, it checks the SHA-256
  evidence it finds for it, and aborts on a malformed or mismatching value. The
  default [checksum policy](README.md#global-checksum-policy), `if-present`,
  accepts an asset that has no published checksum; `required` rejects it.
  `self-upgrade` and `lock` always use `if-present`, and `apply --lock` does not
  guarantee enforcement of `required`. A recipe that names its own checksum
  asset is verified against that asset instead. A checksum published next to an
  asset does not protect against a compromised publisher.
- **Lockfiles.** [`apply --lock`](README.md#behavior) rejects drift in the
  recorded release and asset metadata. Before installing, it checks each
  artifact that it downloads during preflight against the recorded size and
  SHA-256. A lockfile is not signed and is not proof of origin.
- **Recipe sources.** Remote recipe registries are
  [denied by default](README.md#remote-recipe-source-policy) and must be allowed
  explicitly. A local file passed with `--recipe` is not subject to that
  allowlist. Allowing a source does not prove who wrote a recipe.
- **Resource limits.** Downloads and archive extraction have finite,
  [configurable limits](README.md#configuration).
- **Build provenance.** zenget does **not** verify the build provenance of the
  upstream tools it installs, and it does not scan or sandbox them. The
  [provenance attached to zenget's releases](docs/releasing.md) covers only
  zenget's own published files, and zenget does not check it itself, including
  during `self-upgrade`.
- **Telemetry.** Usage tracking and
  [usage upload](README.md#configuration) are opt-in and disabled by default.
