# Lab 39 — Investigation Notes
## RC4-Like Configuration Fixture Analysis

## 1. Investigation Overview

This investigation examined a synthetic JSON configuration fixture designed to resemble a structured configuration artifact containing RC4-like cryptographic references.

The objective was to identify the artifact's format, preserve the original, verify the working copy, inspect its configuration structure, extract relevant fields, and document findings without executing anything or generating network activity.

**Investigation date:** 2 December 2026  
**Environment:** Ubuntu 24.04.5 LTS on WSL  
**Analysis type:** Static configuration analysis

### Investigation Scope

- File identification and metadata collection.
- SHA-256 hash verification.
- JSON structure validation.
- Configuration-field extraction.
- Cryptographic-related reference examination.
- Network and timing field analysis.
- Feature-flag review.
- String and hexadecimal inspection.
- Evidence documentation.

No malware execution, decryption, or network communication was performed.

## 2. Evidence Identification

| Property | Observed value |
|---|---|
| Artifact name | `rc4-like-config.json` |
| Initial location | `sample-intake/` |
| Preserved copy | `samples-original/` |
| Analysis copy | `working-copy/` |
| File type | JSON text data |
| File size | 885 bytes |
| Configuration version | `1.2` |
| Fixture type | `synthetic_static_analysis` |

### SHA-256

```text
bc43c2c6302e18be109d5932a705f05ff15ddd35508a5d805f82ee786886babf
```

The SHA-256 hashes of the original and working copy matched.

The `cmp` command produced no difference output and returned exit status `0`.

**Assessment:** The original and working copies were identical at the time of verification.

## 3. File Metadata

The file was identified using `file` as:

```text
JSON text data
```

The `stat` output recorded the following:

| Property | Observed value |
|---|---|
| Size | 885 bytes |
| File type | Regular file |
| Permissions | `0644` |
| Owner | `abhinav` |
| Group | `abhinav` |
| Access time | 2026-12-02 01:57:16.655998279 +0000 |
| Modification time | 2026-12-02 01:57:07.862520446 +0000 |
| Change time | 2026-12-02 01:57:07.862520446 +0000 |
| Birth time | 2026-12-02 01:57:07.860123286 +0000 |

These are filesystem timestamps reported by WSL. They should not be interpreted as proof of when the configuration data was originally authored.

## 4. JSON Structure Analysis

The configuration passed validation using:

```bash
jq empty working-copy/rc4-like-config.json
```

The command returned exit status:

```text
0
```

Nine top-level fields were identified:

1. `campaign_id`
2. `config_version`
3. `crypto`
4. `features`
5. `fixture_name`
6. `fixture_type`
7. `metadata`
8. `network`
9. `timing`

### Structure Counts

| Section | Number of fields |
|---|---:|
| Top-level | 9 |
| Crypto | 4 |
| Network | 4 |
| Timing | 3 |
| Features | 3 |

**Assessment:** The fixture is syntactically valid JSON and contains the expected structured sections.

JSON validation confirms that the document can be parsed. It does not independently validate the meaning or operational correctness of its values.

## 5. General Configuration Metadata

| Field | Observed value |
|---|---|
| Fixture name | `Lab39-RC4-Like-Configuration` |
| Fixture type | `synthetic_static_analysis` |
| Configuration version | `1.2` |
| Campaign ID | `TRAINING-CAMPAIGN-039` |
| Created for | `DFIR Training` |
| Lab number | `39` |
| Execution required | `false` |

### Interpretation

The metadata explicitly identifies the artifact as a synthetic static-analysis fixture created for training.

The campaign identifier is an illustrative value. It should not be treated as evidence of a real campaign or threat-actor attribution.

## 6. Cryptographic-Related Configuration Analysis

The `crypto` section contained four fields.

| Field | Observed value |
|---|---|
| `algorithm_label` | `RC4-like` |
| `key_reference` | `SYNTHETIC-KEY-REFERENCE-039` |
| `encrypted_config_present` | `true` |
| `encrypted_config_placeholder` | `SYNTHETIC-ENCODED-DATA-NOT-CIPHERTEXT` |

### Observations

- An RC4-like algorithm label is present.
- A synthetic key-reference field is present.
- A Boolean field indicates that the fixture models an encrypted-configuration entry.
- The associated value is explicitly a synthetic placeholder.
- The placeholder states that it is not ciphertext.

### Interpretation

The fixture demonstrates how an analyst may identify cryptographic-related fields in a configuration artifact.

However, the contents do not demonstrate an actual RC4 implementation, a valid encryption key, or encrypted configuration data.

The Boolean value `true` is part of the fixture's structure. It does not override the explicit description of the placeholder.

### Assessment

| Question | Assessment |
|---|---|
| Is an RC4-like label present? | Yes |
| Is a key-reference field present? | Yes |
| Is actual ciphertext present? | No |
| Is an RC4 implementation demonstrated? | No |
| Is the key reference validated? | No |
| Was decryption performed? | No |

## 7. Network Configuration Analysis

The `network` section contained four fields.

| Field | Observed value |
|---|---|
| `server_address` | `192.0.2.25` |
| `port` | `8443` |
| `uri_path` | `/training/config` |
| `user_agent` | `Lab39-SyntheticClient/1.0` |

### Interpretation

The fields resemble network configuration that might be found in a structured malware configuration.

The address `192.0.2.25` is within a documentation-only IPv4 range. It is an illustrative value, not a real C2 indicator.

No connection was attempted. The presence of an address, port, URI path, or user-agent in the JSON file does not demonstrate actual network activity.

## 8. Timing Configuration Analysis

The `timing` section contained:

| Field | Observed value |
|---|---:|
| `beacon_interval_seconds` | 300 |
| `retry_interval_seconds` | 60 |
| `timeout_seconds` | 15 |

### Interpretation

The field names and values resemble operational timing settings.

They could represent communication intervals, retry behavior, or timeout configuration in a hypothetical application.

The fixture does not establish that these settings were used by a running process.

No beaconing, retry attempts, or network events were generated.

## 9. Feature-Flag Analysis

The `features` section contained:

| Field | Observed value |
|---|---|
| `persistence_enabled` | `false` |
| `collection_enabled` | `false` |
| `training_mode` | `true` |

### Interpretation

The fixture represents persistence and collection as disabled and training mode as enabled.

These are configuration values rather than observed runtime events. They do not prove how an actual program would behave.

## 10. String Analysis

The artifact was examined using `strings`.

Targeted searches covered:

- RC4 and cipher terminology.
- Crypto and key references.
- Encryption-related terminology.
- Network-related terms.
- Timing and feature settings.

### Observations

The string output reproduced readable JSON field names and values.

The crypto-related search identified:

- `RC4-like`
- `SYNTHETIC-KEY-REFERENCE-039`
- `encrypted_config_present`
- `SYNTHETIC-ENCODED-DATA-NOT-CIPHERTEXT`

The network-related search identified the configured address, port, URI path, and user-agent.

### Search Interpretation Caution

The searches used broad case-insensitive substring patterns.

A keyword match does not necessarily identify a standalone field or indicator.

For example, the pattern `ip` can match the letters inside `CIPHERTEXT`. That match is not evidence of an IP address.

The parsed JSON structure was treated as the authoritative representation of the configuration fields. The `strings` output was used as supplementary inspection.

## 11. Hexadecimal Inspection

The first 256 bytes were examined using `xxd`.

The output showed readable JSON characters represented as hexadecimal bytes.

Examples included:

| Character | Hexadecimal representation |
|---|---|
| `{` | `7b` |
| `"` | `22` |
| `R` | `52` |
| `C` | `43` |
| `4` | `34` |

**Assessment:** The inspected bytes are consistent with a text-based JSON artifact. This inspection did not demonstrate encryption or reveal an executable binary structure.

## 12. Evidence Inventory

The investigation generated the following analysis and evidence outputs.

### Metadata

- `metadata/file-metadata.txt`
- `metadata/file-type.txt`
- `metadata/original-sha256.txt`

### Analysis

- `analysis/analyst-observations.txt`
- `analysis/config-structure-summary.txt`
- `analysis/crypto-fields.json`
- `analysis/feature-fields.json`
- `analysis/feature-flags.json`
- `analysis/fixture-metadata.json`
- `analysis/formatted-config.json`
- `analysis/general-fields.json`
- `analysis/general-metadata.txt`
- `analysis/network-fields.json`
- `analysis/strings-output.txt`
- `analysis/timing-fields.json`

### Evidence

- `evidence/crypto-string-search.txt`
- `evidence/file-inventory.txt`
- `evidence/final-hash-inventory.txt`
- `evidence/hash-comparison.txt`
- `evidence/hex-header.txt`

### Reporting

- `reports/triage-summary.txt`

### Evidence Inventory Note

The first generated `evidence/file-inventory.txt` included itself as a zero-byte entry. The cause was that the output file was created inside the directory being enumerated.

The inventory should be regenerated while excluding itself before treating it as a final repository inventory.

## 13. Evidence-Based Assessment

| Question | Assessment |
|---|---|
| Is the file valid JSON? | Yes |
| Is the artifact identified as synthetic? | Yes |
| Is an RC4-like label present? | Yes |
| Is a key-reference field present? | Yes |
| Is actual ciphertext present? | No |
| Was an RC4 implementation confirmed? | No |
| Was decryption performed? | No |
| Are network configuration fields present? | Yes |
| Was network activity observed? | No |
| Were malware or payloads executed? | No |
| Did original and working-copy hashes match? | Yes |

## 14. Conclusion

Lab 39 successfully demonstrated static triage of a synthetic RC4-like configuration fixture.

The analysis identified a valid JSON structure containing general metadata, crypto-related references, network settings, timing values, and feature flags.

The original and working-copy SHA-256 values matched, and the file comparison confirmed that both copies were identical during verification.

The artifact contains an RC4-like label and a synthetic key reference, but it does not contain actual ciphertext or demonstrate an RC4 implementation.

The findings are limited to the fixture's documented contents. No malware execution, decryption, real network communication, or threat attribution was established.
