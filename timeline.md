# Lab 39 — Investigation Timeline
## RC4-Like Configuration Fixture Analysis

**Investigation date:** 2 December 2026  
**Environment:** Ubuntu 24.04.5 LTS on WSL  
**Analysis type:** Static configuration analysis

This timeline records the chronological sequence of activities performed during the investigation. It follows the order of the recorded lab work and does not assign unsupported timestamps to individual analysis stages.

## Phase 1 — Workspace Preparation

**Activity:** Created the Lab 39 directory structure.

Directories established:

- `sample-intake`
- `samples-original`
- `working-copy`
- `metadata`
- `analysis`
- `evidence`
- `reports`
- `logs`

**Result:** The investigation workspace was created successfully under:

```text
/home/abhinav/malware-yara-labs/lab39
```

## Phase 2 — Tool Installation and Verification

**Activity:** Updated Ubuntu package lists and installed the required analysis utilities.

Tools installed or verified:

- jq
- file
- binutils
- coreutils
- grep
- sed
- gawk

**Observed versions:**

| Tool | Version |
|---|---|
| jq | 1.7 |
| file | 5.45 |
| sha256sum | GNU coreutils 9.4 |
| strings | GNU Binutils 2.42 |

**Result:** The required command-line tools were available.

## Phase 3 — Synthetic Fixture Creation

**Activity:** Created the JSON configuration fixture.

Artifact:

```text
sample-intake/rc4-like-config.json
```

The fixture contained:

- General configuration metadata.
- An RC4-like algorithm label.
- A synthetic key reference.
- An encrypted-configuration placeholder.
- Network-related fields.
- Timing settings.
- Feature flags.

**Result:** The fixture was created successfully and identified as JSON text data.

The file listing recorded its size as 885 bytes.

## Phase 4 — JSON Syntax Validation

**Activity:** Validated the fixture using `jq`.

Command:

```bash
jq empty sample-intake/rc4-like-config.json
```

**Result:** The command returned exit status `0`.

The fixture was valid JSON.

## Phase 5 — Evidence Preservation and Hash Verification

**Activity:** Copied the fixture into the original evidence directory and created a working copy.

Files created:

```text
samples-original/rc4-like-config.json
working-copy/rc4-like-config.json
```

**SHA-256 result:**

```text
bc43c2c6302e18be109d5932a705f05ff15ddd35508a5d805f82ee786886babf
```

The same hash was recorded for both files.

The `cmp` command returned exit status `0`.

**Result:** Original and working copies were identical during comparison.

## Phase 6 — Metadata Collection

**Activity:** Examined the preserved original using `stat`, `file`, and `sha256sum`.

Evidence generated:

- `metadata/file-metadata.txt`
- `metadata/file-type.txt`
- `metadata/original-sha256.txt`

**Result:** The file was identified as JSON text data, with a recorded size of 885 bytes and permissions `0644`.

Filesystem timestamps were collected and recorded with the UTC offset shown by WSL.

## Phase 7 — Initial Configuration Examination

**Activity:** Parsed the working copy using `jq`.

The nine top-level fields were identified.

The full formatted configuration was saved as:

```text
analysis/formatted-config.json
```

**Result:** The configuration structure was readable and contained the expected sections.

## Phase 8 — General Metadata Analysis

**Activity:** Extracted the fixture name, fixture type, configuration version, campaign identifier, and metadata fields.

Key values:

- Fixture name: `Lab39-RC4-Like-Configuration`
- Fixture type: `synthetic_static_analysis`
- Configuration version: `1.2`
- Campaign ID: `TRAINING-CAMPAIGN-039`

Evidence generated:

- `analysis/general-metadata.txt`
- `analysis/general-fields.json`

**Result:** General configuration metadata was documented.

## Phase 9 — Cryptographic-Related Field Analysis

**Activity:** Examined the `crypto` section.

Key observations:

- Algorithm label: `RC4-like`
- Key reference: `SYNTHETIC-KEY-REFERENCE-039`
- Encrypted-configuration indicator: `true`
- Encrypted-data field: synthetic placeholder

Evidence generated:

- `analysis/crypto-fields.json`
- `evidence/crypto-string-search.txt`

**Result:** Crypto-related references were identified.

Actual RC4 encryption and ciphertext were not demonstrated.

## Phase 10 — Network Configuration Analysis

**Activity:** Examined the `network` section.

Values identified:

- Address: `192.0.2.25`
- Port: `8443`
- URI path: `/training/config`
- User-agent: `Lab39-SyntheticClient/1.0`

Evidence generated:

```text
analysis/network-fields.json
```

**Result:** Network-related configuration fields were extracted.

No network communication was initiated.

## Phase 11 — Timing and Feature-Flag Analysis

**Activity:** Examined operational timing values and feature settings.

Timing values identified:

- Beacon interval: 300 seconds.
- Retry interval: 60 seconds.
- Timeout: 15 seconds.

Feature values identified:

- Persistence enabled: `false`.
- Collection enabled: `false`.
- Training mode: `true`.

Evidence generated:

- `analysis/timing-fields.json`
- `analysis/feature-flags.json`
- `analysis/feature-fields.json`

**Result:** Timing and feature configuration values were documented.

## Phase 12 — String Analysis

**Activity:** Examined printable strings and performed targeted keyword searches.

Search categories included:

- RC4 and cipher terminology.
- Crypto and key references.
- Network-related terminology.
- Timing and feature-related terminology.

Evidence generated:

```text
analysis/strings-output.txt
evidence/crypto-string-search.txt
```

**Result:** Readable configuration strings and relevant field names were identified.

Broad substring-search results were interpreted carefully to avoid treating partial keyword matches as confirmed indicators.

## Phase 13 — Hexadecimal Inspection

**Activity:** Examined the first 256 bytes of the working copy using `xxd`.

Evidence generated:

```text
evidence/hex-header.txt
```

**Result:** The inspected bytes were consistent with the artifact's readable JSON structure.

## Phase 14 — Configuration Structure Summary

**Activity:** Counted top-level and nested configuration fields.

Observed counts:

| Section | Field count |
|---|---:|
| Top-level | 9 |
| Crypto | 4 |
| Network | 4 |
| Timing | 3 |
| Features | 3 |

Evidence generated:

```text
analysis/config-structure-summary.txt
```

**Result:** The configuration structure was summarized.

## Phase 15 — Analyst Observations

**Activity:** Created the evidence-based observation record.

File:

```text
analysis/analyst-observations.txt
```

The document separated:

- Observed evidence.
- Analyst interpretation.
- Investigation limitations.

**Result:** The observations recorded that the fixture was synthetic and that actual encryption, malware execution, and network activity were not demonstrated.

## Phase 16 — Evidence Inventory Generation

**Activity:** Generated a file inventory for the investigation workspace.

File:

```text
evidence/file-inventory.txt
```

**Observation:** The generated inventory included its own output file as a zero-byte entry because the output file was created inside the directory being enumerated.

**Correction identified:** The inventory command should exclude `evidence/file-inventory.txt` when regenerating the file list.

**Result:** The issue was identified and a corrected command was documented in the troubleshooting notes. The inventory should be regenerated before it is treated as final.

## Phase 17 — Final Hash Inventory

**Activity:** Recalculated hashes for the original and working copy.

File:

```text
evidence/final-hash-inventory.txt
```

**Result:** Both copies retained the same SHA-256 value during the final comparison.

## Phase 18 — Final Triage Report

**Activity:** Created the final investigation summary.

File:

```text
reports/triage-summary.txt
```

The report documented:

- Artifact identification.
- Configuration findings.
- Cryptographic assessment.
- Network assessment.
- Execution assessment.
- Investigation limitations.
- Final conclusion.

**Result:** The report was displayed and reviewed.

## Final Investigation Status

| Activity | Status |
|---|---|
| Workspace preparation | Completed |
| Tool installation | Completed |
| Synthetic fixture creation | Completed |
| JSON validation | Successful |
| Original preservation | Completed |
| Working-copy creation | Completed |
| Hash verification | Successful |
| Metadata collection | Completed |
| Configuration extraction | Completed |
| Crypto-reference analysis | Completed |
| Network-field analysis | Completed |
| Timing analysis | Completed |
| Feature-flag analysis | Completed |
| String analysis | Completed |
| Hexadecimal inspection | Completed |
| Analyst observations | Created |
| Evidence inventory | Generated; self-reference correction pending |
| Triage report | Created and reviewed |

## Closing Assessment

The investigation successfully demonstrated static analysis of a synthetic RC4-like configuration fixture.

The artifact contained structured configuration fields and cryptographic-related references, but no actual ciphertext or verified RC4 implementation.

The investigation did not execute malware, perform decryption, or initiate network communication.
