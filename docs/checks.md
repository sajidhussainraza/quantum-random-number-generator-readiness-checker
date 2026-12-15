# Checks

## Entropy source not validated

Key `entropy_source_validated`, severity critical, weight 20. Unvalidated quantum noise claims cannot support key generation. Fix: Validate the entropy source against SP 800-90B style tests.

## No continuous health tests

Key `continuous_health_tests`, severity critical, weight 18. A failing device silently degrades to predictable output. Fix: Run startup and continuous health tests with fail-closed behaviour.

## Post-processing not documented

Key `post_processing_documented`, severity high, weight 14. Conditioning choices change the real entropy delivered. Fix: Document extraction and conditioning with entropy accounting.

## No seeded CSPRNG fallback

Key `fallback_csprng_seeded`, severity high, weight 12. QRNG outage must not halt or weaken key generation. Fix: Seed a vetted CSPRNG and fail over automatically.

## No certification evidence

Key `certification_evidence`, severity high, weight 12. Uncertified devices cannot be trusted in regulated estates. Fix: Require recognised certification or independent evaluation.

## No tamper detection

Key `tamper_detection`, severity medium, weight 10. Physical interference with optics changes output statistics. Fix: Add tamper-evident enclosure and anomaly alarms.

## Throughput has no headroom

Key `throughput_headroom`, severity medium, weight 8. Starved consumers reuse or stretch random material. Fix: Provision at least twice peak entropy demand.

## QRNG not monitored

Key `monitoring_integrated`, severity low, weight 6. Silent degradation is discovered at audit, not at failure. Fix: Monitor health-test status and output rates centrally.
