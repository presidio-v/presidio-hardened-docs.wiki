# Dev Updates

## presidio-hardened-arch-translucency — v0.5.0 shipped

**2026-03-28 — Felix Mueller**

Shipped v0.5.0 of `pat` (Architectural Translucency Analyzer). Main addition: live AWS on-demand pricing via the public AWS Pricing API — no credentials needed. `pat cost --cloud aws --region us-east-1 --instance-type m5.large` now fetches real EC2 and Fargate prices instead of requiring manual `--cost-per-X-hour` inputs. Results are cached locally for 24h at `~/.pat/pricing-cache.json`.

Up next: v0.6.0 — multi-cloud billing (reserved/spot pricing for AWS, plus GCP and Azure support).

PyPI: `pip install presidio-hardened-arch-translucency`
