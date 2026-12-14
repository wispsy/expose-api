# Qualifying a release

Run `python scripts/verify.py` from a clean checkout with CPython 3.14. To
qualify a version tag, use `python scripts/verify.py --tag vVERSION`, substituting
the actual version. The resulting receipt covers the exact archives and their
fresh installations, including the optional Backpack and validation profiles.

Pushing a tag or recording a GitHub release does **not** publish. The GitHub
Release workflow can be dispatched manually on a matching version tag
reachable from main. Publication is off by default. Once separately authorized,
verify that the tag is protected and PyPI Trusted Publishing points to
`wispsy/expose-api`, `release.yaml`, environment `pypi`. Then opt in to the
separate upload job. It checks the archive hashes against the verification
receipt and refuses an existing version. Compare the registry's artifact hashes
and run an independent fresh install before reporting publication as complete.

Do not reuse a published tag/version or publish artifacts rebuilt after
verification. Local and hosted qualification do not deploy any service.
