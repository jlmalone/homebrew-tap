# Homebrew Tap

Homebrew formulae and macOS casks for the projects listed below.

## Install

```bash
brew tap jlmalone/tap
brew install choam
```

## Update

```bash
brew update
brew upgrade choam
```

## Available Formulae

| Formula | Description |
|---------|-------------|
| `choam` | Cross-machine file synchronization for large media repositories |
| `darkmesh` | Tailscale and VPN recovery with port-scoped transfer protection |
| `galactica` | Charter Forge and the Galactica command-line client |
| `gambit` | Kotlin client for the Gambit chess protocol and tracker |
| `learnchinese` | Terminal client for studying Mandarin |
| `redo` | Local-first distributed task manager |

## Available Casks

Install a cask with `brew install --cask <name>`.

| Cask | Description |
|------|-------------|
| `ergosphere` | YouTube content management and downloads |
| `mythoman` | Utility shell and project launcher |
| `server-monitor` | Menu-bar monitor for services, network protection, and file transfers |

## Darkmesh ecosystem

The Darkmesh and CHOAM formulae and the Server Monitor cask each pin a
distribution artifact and its SHA-256 digest. Sietch is a source dependency
of CHOAM and has no separate formula in this tap. Use the formula or cask
definition to identify the packaged artifact, and check the running component
on each host when diagnosing version or capability differences.

The [Darkmesh release manifest](darkmesh-release-manifest.json) records the
packaged versions, source revisions, artifact URLs, sizes and digests, and
known status schemas. The current package URLs and digests match the tap
definitions and GitHub release asset metadata. The `legacy-split` posture format denotes separate desired
and enforced profile files and a separate host policy flag. The packaged
Darkmesh source commit and preceding pinned archive both use this format.
A null field means the manifest supplies no assertion. This
includes the Sietch revision embedded in the recorded CHOAM release and the
eligibility of previous artifacts for rollback. Update the manifest alongside
each package pin and record the exact revisions used to build that artifact.
Installed and running identities require independent host observations.

`previousPackage` records the earlier package pin, including its tap commit,
artifact URL, release asset size in bytes, and expected digest. The recorded
sizes come from GitHub release asset metadata. Before rollback, verify the archive bytes
and confirm that the earlier release can read the host's current configuration
and persistent data. `previousCompatible: null` means rollback compatibility
has not been established.
Where an earlier package declares `statusSchemasPublished`, the list comes
from the healthcheck script inside the digest-verified archive.

`catalogFormats: []` for CHOAM means the recorded version lacks the newer
offline catalog exchange formats. The current pin's declaration comes from
its source commit. The earlier pin's declaration and embedded Sietch JAR
digest come from the verified ZIP. The JAR digest identifies those bytes.
Its source commit remains unknown. Future CHOAM archives can declare the
exact `SIETCH_RELEASE_REVISION` recorded by their build.

The Server Monitor supervisor configuration and accepted status schema
declarations come from the packaged source commit and the earlier release
tag. `sourceTagCommit` identifies the tag evidence. It does not identify
the running software reported by a host.
