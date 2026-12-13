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
