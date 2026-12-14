# Portable acceptance runners

Use a clean checkout and CPython 3.14, then run `python scripts/verify.py`.
Evok installs pinned tools; Peaches checks the base suite. The distribution
checks build with Evok Build and qualify the actual wheel and sdist, including
independent compiled validation and Backpack profiles. Receipts identify the
operating system and architecture.

GitHub **CI 🍑** is manual or called by manual release qualification; its matrix
covers Linux, macOS Intel and Windows. In GitLab, manually start a branch
pipeline and play **CI 🍑**. Ordinary pushes and pull requests start no jobs.
An explicit protected-tag dispatch with publication opted in is separate
from verification. No package or service is published by local verification.
