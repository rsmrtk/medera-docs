# ADR-0005: images by digest, mirrored in GHCR

Status: accepted (2026-12-28).

## Facts
Upstream OpenMRS backend, frontend and MariaDB images are multi-arch (amd64, arm64). The upstream tags `qa` and `nightly` move. The `…-3-db:nightly-with-data` image is amd64 only and is not used.

## Decision
The `images.yml` workflow in `medera-workflow` copies the whole image index to `ghcr.io/rsmrtk/medera/<name>` with the same digest, scans it, attaches an SBOM and signs our copy with keyless cosign. `images/images.txt` holds the current versions. Kyverno accepts only images with our signature.

Images are not rebuilt from a Dockerfile. Medera branding is mounted as configuration (ADR-0016), so the digest stays equal to upstream.

## Cost
We depend on what upstream puts into the images, such as nginx running as root in the frontend (ADR-0009). The upstream signature itself has not been verified with `cosign verify`.
