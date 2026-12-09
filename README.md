# @pqblocks/pqc-compat-registry

[![npm version](https://img.shields.io/npm/v/@pqblocks/pqc-compat-registry.svg)](https://www.npmjs.com/package/@pqblocks/pqc-compat-registry)
[![Docs](https://img.shields.io/badge/docs-pqblocks.github.io-059669.svg)](https://pqblocks.github.io/packages/pqc-compat-registry/)

A registry of NIST post-quantum algorithm identifiers — OIDs, key and signature sizes, and security strengths for the 18 FIPS 203/204/205 parameter sets — for developers building PQC compliance and interop tooling.

Use it whenever you need to translate between a NIST parameter-set name (e.g. `ML-KEM-768`), its ASN.1 OID, and its wire-format sizes, without hand-copying tables.

Standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), RFC 9881 / RFC 9909 / RFC 9935 OID assignments.

## Why PQBlocks

Hand-maintained copies of the FIPS parameter tables drift. This package is a single canonical, typed source of truth: 18 parameter sets with dotted OIDs, component lists, key/signature/shared-secret lengths, and security categories (lambda), plus OID parsing and size validators that throw typed errors.

## Installation

```bash
npm install @pqblocks/pqc-compat-registry
```

Package & documentation: [npm (`@pqblocks/pqc-compat-registry`)](https://www.npmjs.com/package/@pqblocks/pqc-compat-registry) · [PQBlocks Docs](https://pqblocks.github.io/packages/pqc-compat-registry/)

Requires Node.js >= 20. No runtime dependencies; TypeScript types are bundled.

## Usage

```js
import { algorithms, parse_oid, validate_oid, get_oid_by_algorithm,
         validate_parameter_sizes, validate_slh_dsa_sizes, ALL_ALGORITHMS } from '@pqblocks/pqc-compat-registry';

// 1. Look up a parameter set by name
const kem = algorithms['ml-kem-768'];
console.log(kem.oid_dotted);        // '2.16.840.1.101.3.4.4.2'
console.log(kem.key_length);        // 1184 (encapsulation key bytes)
console.log(kem.security_lambda);   // 192

// 2. Parse an OID back to its algorithm
const r = parse_oid('2.16.840.1.101.3.4.3.19');
console.log(r.algorithm);           // 'ml-dsa-87'

// 3. Validate that observed sizes match the FIPS table
console.log(validate_oid('2.16.840.1.101.3.4.4.1'));                 // true
console.log(validate_parameter_sizes('ml-dsa-44',
  { public_key: 2560, private_key: 1312, signature: 2420 }));        // { valid: true, ... }
console.log(validate_slh_dsa_sizes('slh-dsa-sha2-128s',
  { private_key: 64, public_key: 32, signature: 7856 }));            // { valid: true, ... }

// 4. Reverse lookup: name -> OID
console.log(get_oid_by_algorithm('slh-dsa-shake-256f')); // '2.16.840.1.101.3.4.3.31'
console.log(ALL_ALGORITHMS.length);                              // 18
```

CLI: `npx pqc-registry <oid|algorithm>` prints the matching entry as JSON.

## Architecture

```mermaid
flowchart TD
    subgraph Consumers["Callers & CLI"]
        App["Application / Compliance Tooling"]
        CLI["pqc-registry CLI (bin/registry-cli.js)"]
    end

    subgraph Entry["Public Surface (src/index.ts)"]
        API["algorithms / ALL_ALGORITHMS / ALL_OIDS / Validators"]
    end

    subgraph Modules["Core Registry & Validators"]
        Reg["registry.ts (18 FIPS 203/204/205 AlgorithmSpec entries)"]
        OID["oid_parser.ts (parse_oid, validate_oid, get_oid_by_algorithm, is_slh_dsa_oid)"]
        Param["parameter_validator.ts (FIPS_TABLES, validate_parameter_sizes)"]
        SLH["slh_validator.ts (SLH_DSA_TABLES, validate_slh_dsa_sizes)"]
    end

    subgraph Outcomes["Outputs (No Crypto Operations)"]
        Ok["AlgorithmSpec / OidParseResult / SizeValidationResult"]
        Err["Typed Errors (E_INVALID_OID / E_NOT_REGISTERED)"]
    end

    App & CLI --> API
    API --> OID & Param & SLH
    OID & Param & SLH --> Reg
    OID & Param & SLH --> Ok & Err
```

```mermaid
sequenceDiagram
    autonumber
    participant Caller as "Caller / pqc-registry CLI"
    participant OID as "oid_parser.ts"
    participant Param as "parameter_validator.ts"
    participant SLH as "slh_validator.ts"
    participant Reg as "registry.ts (algorithms)"

    Caller->>OID: "parse_oid(oidStr)"
    OID->>Reg: "Lookup OID_TO_ALGO[oidStr]"
    alt "Registered OID"
        Reg-->>OID: "AlgorithmSpec"
        OID-->>Caller: "OidParseResult (algorithm, fips, security_lambda)"
    else "Malformed or unknown OID"
        OID-->>Caller: "Throw E_INVALID_OID or E_NOT_REGISTERED"
    end

    Caller->>Param: "validate_parameter_sizes(algorithm, sizes)"
    Param->>Param: "get_expected_sizes(algorithm) from FIPS_TABLES"
    Param-->>Caller: "{valid: true} or {valid: false, errors}"

    Caller->>SLH: "validate_slh_dsa_sizes(algorithm, sizes)"
    SLH->>SLH: "Check FIPS 205 Table 2 (private=4n, public=2n, sig)"
    SLH-->>Caller: "{valid: true} or {valid: false, errors}"
```

The package performs no cryptographic operations. It is identifier/metadata only — use a PQC crypto library (e.g. `@noble/post-quantum`) for key generation, encapsulation, signing, and verification.

## API reference

| Export | Type | Description |
|--------|------|-------------|
| `algorithms` | `Record<Algorithm, AlgorithmSpec>` | All 18 parameter sets: `name`, `fips`, `oid_dotted`, `oid_components`, `key_length`, `signature_length`, `shared_secret_length`, `security_lambda`, `description` |
| `ALL_ALGORITHMS` | `string[]` | The 18 registry keys (`'ml-kem-512'` … `'slh-dsa-shake-256f'`) |
| `ALL_OIDS` | `string[]` | The 18 NIST-arc dotted OIDs |
| `parse_oid(oid: string)` | `(oid) => OIDResult \| null` | Dotted OID -> `{ algorithm, ... }`, or `null` if unregistered; throws typed `E_INVALID_OID` on malformed input |
| `validate_oid(oid)` | `(oid) => boolean` | Never throws; `false` for malformed or unknown input |
| `get_oid_by_algorithm(name)` | `(name) => string` | Throws `E_NOT_REGISTERED` for unknown names and prototype-pollution keys (`__proto__`, `constructor`, `toString`) |
| `validate_parameter_sizes(alg, sizes)` | `(alg, {public_key?, private_key?, signature?, ...}) => SizeValidationResult` | Checks observed sizes against the FIPS 203/204/205 table for `alg` |
| `validate_slh_dsa_sizes(alg, sizes)` | `(alg, {private_key, public_key, signature}) => SLHDSASizeValidation` | SLH-DSA-specific check using FIPS 205 Table 2 (private = 4n bytes) |
| `FIPS_TABLES` | `object` | The canonical size tables used by the validators |
| `version`, `license`, `description`, `packageMeta` | `string`/`object` | Package metadata |

Error contract: malformed OIDs raise `E_INVALID_OID`; unknown algorithms raise `E_NOT_REGISTERED`; both are typed errors with `error_code`, `error_message`, and `suggestion` fields. `validate_oid` is the non-throwing variant.

## Limitations

- Covers exactly the 18 FIPS 203/204/205 parameter sets. Other algorithms (e.g. FN-DSA / FIPS 206, HPKE / RFC 9180, LMS/XMSS / SP 800-208) are not supported and return `E_NOT_REGISTERED`.
- No cryptographic operations: no keygen, encapsulation, signing, or verification.
- No performance claims: lookups are O(1) map accesses; no timing numbers are published.
- Not a FIPS 140-3 / CMVP validated module (see SECURITY_NOTES.md).

## Security notes

This package contains no secrets, no key material, and no cryptographic primitives; it is a pure data registry. It is **not** FIPS 140-3 / CMVP validated. See SECURITY_NOTES.md for the full posture.

## Verification

- TESTING.md — test counts, official NIST ACVP vectors used, how to run.
- BENCHMARKS.md — correctness harness results and reproduction.
- EVIDENCE.md — mapping of every registry field to its primary standard source.
- VERIFICATION_REPORT.md — self-verification summary, defects fixed, known limitations.

## Part of PQBlocks

`@pqblocks/pqc-compat-registry` is part of the PQBlocks family of post-quantum packages. Apache-2.0 licensed.
