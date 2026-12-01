# pyrefly-ci-repro

Measures the `cargo build --release` cost in pyrefly-org/pyrefly's
`ci_mypy_primer_run.yml` on GitHub-hosted runners, with and without a shared
target directory, and records a clean build with buildprof. It checks out
pyrefly directly; nothing here is a copy of pyrefly.
