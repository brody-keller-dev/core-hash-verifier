# core-hash-verifier

> Lightweight Python CLI utility (46344b) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/brody-keller-dev/core-hash-verifier.git
cd core-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "echo; vertex; cache"
hash-verifier --verbose
```

## Highlights

- Build `0.3.3` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 brody-keller-dev.
