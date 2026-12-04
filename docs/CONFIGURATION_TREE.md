# Verified package configuration tree

Inventory read directly from the ZIP central directories on the public main branch. This documents the actual archived filenames, not a proposed layout. No extracted source, secrets review, execution or live OCI validation is represented by this inventory.

## repeatable-oci-migrations-1.0.0.zip

```text
└── repeatable-oci-migrations/
    ├── oci-migration-orchestrator/
    │   ├── .gitignore
    │   ├── ASSESSMENT.md
    │   ├── BRIEF.md
    │   ├── demo_v2.py
    │   ├── demo.py
    │   ├── examples/
    │   │   ├── admission_evidence.template.json
    │   │   ├── admission_policy.json
    │   │   ├── demo_output.txt
    │   │   ├── demo_v2_output.txt
    │   │   ├── estate/
    │   │   │   ├── assets.csv
    │   │   │   ├── flows.csv
    │   │   │   └── listeners.csv
    │   │   ├── evidence.json
    │   │   ├── inventory.csv
    │   │   ├── montecarlo_results.json
    │   │   ├── mutate_full_run.txt
    │   │   ├── mutate_results.txt
    │   │   ├── overrides.json
    │   │   └── scale_results.json
    │   ├── Launch.bat
    │   ├── Launch.command
    │   ├── launch.sh
    │   ├── mutate.py
    │   ├── ocio/
    │   │   ├── __init__.py
    │   │   ├── __main__.py
    │   │   ├── admission.py
    │   │   ├── agent.py
    │   │   ├── auth.py
    │   │   ├── capacity.py
    │   │   ├── catalog.py
    │   │   ├── cli.py
    │   │   ├── discovery.py
    │   │   ├── engine.py
    │   │   ├── errors.py
    │   │   ├── factory.py
    │   │   ├── images.py
    │   │   ├── journal.py
    │   │   ├── netpolicy.py
    │   │   ├── ocid.py
    │   │   ├── ocm.py
    │   │   ├── pipeline.py
    │   │   ├── policy.py
    │   │   ├── providers.py
    │   │   ├── shapes.py
    │   │   ├── spec.py
    │   │   ├── synth.py
    │   │   ├── tenancy.py
    │   │   └── ui/
    │   │       ├── __init__.py
    │   │       ├── assets/
    │   │       │   ├── guide.html
    │   │       │   ├── shell.css
    │   │       │   ├── shell.js
    │   │       │   └── wrapper.html
    │   │       ├── guide.py
    │   │       ├── launch.py
    │   │       ├── shell.py
    │   │       └── wrapper.py
    │   ├── pyproject.toml
    │   ├── README.md
    │   ├── RUNBOOK.md
    │   ├── scripts/
    │   │   ├── evidence.py
    │   │   ├── live_smoke.py
    │   │   ├── make_example_estate.py
    │   │   ├── migrate.py
    │   │   ├── montecarlo.py
    │   │   ├── release.py
    │   │   └── scale_test.py
    │   ├── SHA256SUMS
    │   ├── tests/
    │   │   ├── __init__.py
    │   │   ├── test_all.py
    │   │   ├── test_tuneup.py
    │   │   └── test_v2.py
    │   └── TUNEUP_LOG.md
    └── repeatable-oci-migrations.html
```

ZIP central-directory entries: 82 (including directories).

## OCI_Migration_Control_CURRENT_DATA_ONLY_R4.zip

```text
└── OCI_CURRENT_DATA_ONLY_R4/
    ├── 01_planning.png
    ├── 02_discovery.png
    ├── 03_vm_scale.png
    ├── 04_app_scale.png
    ├── 05_waves.png
    ├── 06_trials.png
    ├── 07_tests.png
    ├── 08_mutants.png
    ├── 09_concurrency.png
    ├── 10_cli.png
    ├── cli_checks.json
    ├── CONSOLE_VERIFICATION.md
    ├── evidence.json
    ├── mutations.json
    ├── OCI_Migration_Control_CURRENT_DATA_R4.html
    ├── OCI_Migration_Control_EMAIL_R4.html
    ├── READ_ME.txt
    ├── scale.json
    └── VERIFICATION.md
```

ZIP central-directory entries: 19 (including directories).

## Configuration entry points

- `examples/admission_policy.json` — admission policy example.
- `examples/admission_evidence.template.json` — admission evidence template.
- `examples/overrides.json` — example overrides.
- `examples/inventory.csv` and `examples/estate/*.csv` — example inventory and estate inputs.
- `pyproject.toml` — Python project metadata.
- `ocio/auth.py`, `ocio/tenancy.py`, `ocio/policy.py`, `ocio/netpolicy.py` — configuration-related implementation modules, identified by filename only.

The R4 archive is an evidence/report bundle by file inventory; it is not a replacement source tree. The 1.0.0 archive contains the Python package, scripts, tests, UI assets and examples. Contents and behavior require separate inspection.
