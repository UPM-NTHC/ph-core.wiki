# NamingSystem in PH Core — Concepts, Registry, and the Patient Identity Use Case

> This page merges and replaces the earlier [Practical use of Naming System](Practical-use-of-Naming-System) and [NamingSystem Examples](NamingSystem-Examples) pages. Start here; follow the links for diagrams and raw examples.

---

## What is a `NamingSystem`?

In FHIR, every identifier and every coding carries a `system` URI:

```json
{ "system": "http://philsys.gov.ph/fhir/Identifier/philsys-id", "value": "1234-5678-9101-1213" }
```

That URI is **semantically critical** — it is what tells a receiving system whether the value is a PhilSys number, a PhilHealth PIN, a hospital MRN, or a SNOMED code. A URI alone, however, is opaque. A `NamingSystem` resource is the **catalogue entry** that turns the URI into a governed, discoverable, machine-processable concept:

| Resource | Role |
|---|---|
| `CodeSystem` | Defines actual codes and their meaning |
| `ValueSet` | Selects subsets of codes for a specific use |
| `NamingSystem` | Documents what a URI *is* — its owner, equivalents (OID ↔ URI), and lifecycle |

A `NamingSystem` does **not** validate individual identifier values; it documents and governs the *identity of the system itself*.

---

## Why it matters for Philippine interoperability

### 1. Disambiguation across agencies

The Philippines has identifier systems spread across multiple government agencies — PSA (PhilSys), PhilHealth (PHIC), DOH (NHFR), and individual facilities. Each agency may represent the same conceptual entity differently. A `NamingSystem` entry for each one documents:

- what the system represents
- who owns it
- whether it is authoritative
- equivalent representations (OID, URI, legacy codes)

### 2. Third-party documentation

Unlike `CodeSystem`, which should be authored only by the system owner, **`NamingSystem` can be created by any party that needs to consume or describe a system they do not control**. PH Core can therefore define NamingSystem entries for PhilSys and PhilHealth IDs even though those registries are owned by PSA and PHIC respectively.

### 3. Multiple identifier support

Legacy systems, v2 interfaces, and new FHIR implementations may all use different representations of the same identifier system (OID, URI, assigning authority). A single `NamingSystem` can record all of them with preference and validity period metadata, enabling systematic HL7 v2 ↔ FHIR transformation.

### 4. Governance backbone at national scale

At the scale of a national health information exchange, `NamingSystem` provides:
- a controlled namespace catalogue
- prevention of URI collisions across facilities and programs
- consistent canonical URIs used everywhere in FHIR instances

### 5. Decoupled data instances

FHIR instances carry only the URI. The meaning and metadata live in the `NamingSystem` registry — which can be published in an IG, a terminology server, or both. Systems do not need to embed or replicate metadata; they resolve it.

---

## NamingSystem registry in PH Core

The following `NamingSystem` resources are defined in the IG. These are the **canonical URIs** that must appear in `Identifier.system` (or `Coding.system`) when exchanging the corresponding identifier type in a Philippine FHIR context.

| Title | Canonical URI | Publisher | System URI anchor |
|---|---|---|---|
| PhilSys Identification Number | `http://philsys.gov.ph/fhir/Identifier/philsys-id` | PSA / Philippine Identification System | `PhilSysIDNS` |
| PhilHealth Identification Number (PIN) | `http://philhealth.gov.ph/fhir/Identifier/philhealth-id` | PhilHealth (PHIC) | `PhilHealthIDNS` |
| PhilHealth Accreditation Number (PAN) | `http://nhdr.gov.ph/fhir/Identifier/philhealthaccreditationnumber` | PhilHealth | `PhilHealthPANNS` |
| PhilHealth Employer Number (PEN) | `http://nhdr.gov.ph/fhir/Identifier/philhealthemployernumber` | PhilHealth | `PhilHealthPENNS` |
| PhilHealth Procedure Identifier | `http://philhealth.gov.ph/procedure` | PhilHealth | `PhilHealthProcedureIDNS` |
| DOH National Health Facility Registry Code | `https://fhir.doh.gov.ph/phcore/Identifier/doh-nhfr-code` | DOH | `DOHNHFRCodeNS` |
| DOH Procedure Identifier | `https://fhir.doh.gov.ph/phcore/NamingSystem/procedure-id` | DOH | `DOHProcedureIDNS` |

The crucial join between any FHIR instance and the NamingSystem registry is:

```
Identifier.system == NamingSystem.uniqueId.value
```

---

## Identifier flexibility in the PHCore Patient profile

The `PHCorePatient` profile uses **open slicing** for `Patient.identifier`:

```
* identifier ^slicing.rules = #open   // ← any additional identifier system is allowed
* identifier contains
    PHCorePhilHealthID 0..* MS and    // named slice — optional
    PHCorePhilSysID    0..* MS        // named slice — optional
```

This means:

- **Neither PhilSys nor PhilHealth is required.** Both are `0..*` with `ObligationOptional`.
- **Any other identifier system is permitted.** A facility MRN, a regional health ID, a DOH NHFR code, or a future national identifier can all be included without violating the profile.
- Named slices are guidance, not gates. The profile signals which identifiers are *well-understood* in the Philippine context while leaving the door open for the full diversity of real-world deployments.

This design reflects the current reality: identifier coverage varies widely across facilities, regions, and populations, and the IG must accommodate all of them.

---

## Use case: FHIR Patient Client Registry for the Philippines

> Context from the PH Core community (June 2026):
> *"If I'm building a FHIR Client Registry for the Philippines today, should I be validating Patient resources against PHCore Patient? Would it validate patient identity across the health system, grounded in PhilSys?"*

### Should you validate against `PHCorePatient`?

**Yes.** That is the stated goal of PH Core — to provide a nationally consistent baseline for Patient demographics and identifiers that any Philippine health system implementation can validate against. Validating a Client Registry Patient resource against `PHCorePatient` gives you:

- Conformant demographic structure (name, address, birthDate, gender using PH conventions)
- Recognised identifier slices for PhilSys and PhilHealth
- Compliance with PH-specific extensions (nationality, indigenous group, etc.)

### Functional health identity: PhilSys first, PhilHealth as practical default

In the absence of full PhilSys coverage, **PhilHealth PIN is the practical primary patient identifier** for a Philippine CR today. The reasoning:

| Scenario | Recommended primary identifier |
|---|---|
| Patient is PhilSys-registered | Use `PHCorePhilSysID` (`system`: `http://philsys.gov.ph/fhir/Identifier/philsys-id`) |
| PhilSys not yet available | Use `PHCorePhilHealthID` (`system`: `http://philhealth.gov.ph/fhir/Identifier/philhealth-id`) |
| Neither available | Use facility MRN or other local identifier as an additional open slice |

The PhilHealth PIN has near-universal coverage within the health system (members and dependents) and is the identifier most health facilities already record. It provides a practical bridge until PhilSys coverage is complete.

> **Important:** The IG's open-sliced identifier design explicitly supports this staged approach. A single Patient resource can carry a PhilSys ID, a PhilHealth PIN, and a facility MRN simultaneously — all governed by their respective NamingSystem entries.

### Multiple agency identifiers

The conversation also highlights that any national CR will need to accommodate identifiers from multiple inter-government stakeholders (PSA, PHIC, DOH, LGUs, and others). The NamingSystem registry in PH Core is the mechanism that makes each of these identifier spaces **formally documented and non-colliding**. New identifier systems can be added as additional NamingSystem entries and additional open-slice identifiers in Patient — without breaking existing conformance.

### Example: Patient resource with layered identifiers

```json
{
  "resourceType": "Patient",
  "meta": {
    "profile": ["https://fhir.doh.gov.ph/phcore/StructureDefinition/ph-core-patient"]
  },
  "identifier": [
    {
      "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NI" }] },
      "system": "http://philsys.gov.ph/fhir/Identifier/philsys-id",
      "value": "1234-5678-9101-1213"
    },
    {
      "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NH" }] },
      "system": "http://philhealth.gov.ph/fhir/Identifier/philhealth-id",
      "value": "12-345678901-2"
    },
    {
      "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "MR" }] },
      "system": "http://example-hospital.ph/fhir/Identifier/mrn",
      "value": "MRN-00001"
    }
  ],
  "name": [{ "family": "Dela Cruz", "given": ["Juan"] }],
  "birthDate": "1985-03-15",
  "gender": "male"
}
```

The third identifier (MRN) is a local open-slice identifier. It is perfectly valid under `PHCorePatient` because slicing is open. If the hospital later registers its MRN system as a NamingSystem resource, that identifier becomes fully governed as well.

---

## Technical model

The runtime / governance split:

```
[Runtime — FHIR instance]
  Patient.identifier.system  ──────────────────────────────────────┐
  Patient.identifier.value                                          │  join on value
                                                                    ↓
[Governance — PH Core IG]
  NamingSystem.uniqueId.value  (e.g. http://philsys.gov.ph/…)
  NamingSystem.name
  NamingSystem.publisher
  NamingSystem.uniqueId.type   (uri | oid | other)
  NamingSystem.uniqueId.preferred
  NamingSystem.uniqueId.period
```

For class diagrams and object diagram walkthroughs, see [NamingSystem Examples](NamingSystem-Examples).

---

## When NamingSystem becomes genuinely valuable

- You integrate more than two systems with different identifier schemes (true for any Philippine CR)
- You need to support both OID and URI representations (e.g. for HL7 v2 ↔ FHIR pipelines)
- You run a national or multi-institutional IG (PH Core is exactly this)
- You want governed URI namespaces that prevent URI collisions across agencies

At the scale of Philippine national health data exchange, NamingSystem is not optional — it is the governance backbone that makes identifier interoperability reproducible and auditable.
