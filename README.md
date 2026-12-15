<p align="center">
  <img src="assets/banner.svg" alt="Quantum Random Number Generator Readiness Checker banner" width="1280">
</p>

<h1 align="center">Quantum Random Number Generator Readiness Checker</h1>

<p align="center"><strong>Assess declared QRNG deployments for entropy validation, health tests, post-processing, fallback and certification evidence. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Quantum randomness still needs engineering discipline. This tool turns a declared QRNG unit posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 quantum_random_number_generator_readiness_checker.py examples/sample-hardened.json
python3 quantum_random_number_generator_readiness_checker.py examples/sample-exposed.json --format json
python3 quantum_random_number_generator_readiness_checker.py examples/sample-critical.json --format csv --output report.csv
python3 quantum_random_number_generator_readiness_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "qrng_units": [
    {"id": "QRNG-unit-1", "criticality": "critical",
     "entropy_source_validated": true, "continuous_health_tests": false}
  ]
}
```

Each QRNG unit declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `entropy_source_validated` | critical | 20 | Entropy source not validated |
| `continuous_health_tests` | critical | 18 | No continuous health tests |
| `post_processing_documented` | high | 14 | Post-processing not documented |
| `fallback_csprng_seeded` | high | 12 | No seeded CSPRNG fallback |
| `certification_evidence` | high | 12 | No certification evidence |
| `tamper_detection` | medium | 10 | No tamper detection |
| `throughput_headroom` | medium | 8 | Throughput has no headroom |
| `monitoring_integrated` | low | 6 | QRNG not monitored |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
