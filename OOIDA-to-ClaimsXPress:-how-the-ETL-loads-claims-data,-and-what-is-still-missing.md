# OOIDA to ClaimsXPress: how the ETL loads claims data, and what is still missing

| | |
|---|---|
| Prepared | 2026-11-25 |
| For | OOIDA conversion team (Myridius, working for Insurity) |
| Sources used | The OOIDA to CXP mapping workbook (Story 9) as captured in the reviewer wiki, the Conversion Design and Technical Architecture documents, status reports up to Nov 15, and a static analysis of the ClaimsXPress repository (tables, stored procedures, classes, screens) |
| Handle with care | Part 4 names ClaimsXPress tables and columns taken from Insurity proprietary source. Keep this file local. |

> **How to read the diagrams.** Diagrams and charts are Mermaid. They render in GitHub, VS Code (with the Mermaid extension) and Obsidian. Every chart has a plain text table next to it, so nothing is lost if your viewer does not render Mermaid.

## Contents
1. [Summary](#1-summary)
2. [How the ETL moves the data](#2-how-the-etl-moves-the-data)
3. [Mapping comparison](#3-mapping-comparison-ooida-source-to-claimsxpress-target)
4. [Holes: what ClaimsXPress has that the conversion does not cover](#4-holes-what-claimsxpress-has-that-the-conversion-does-not-cover)
5. [Suggested next steps and questions](#5-suggested-next-steps-and-questions)
6. [Appendix](#6-appendix)

## 1. Summary

The ETL reads OOIDA claims from MS Access files (the 2021 migrated data, about 13GB), lands them in SQL Server, reshapes them in layers, and loads them into the ClaimsXPress (CXP) database. The mapping workbook targets **15 CXP tables** with **692 target columns**.

- **81 columns (12%)** are filled from a named OOIDA source column.
- **138 columns (20%)** are system generated (keys, audit fields, lookups of other loaded rows).
- **300 columns (43%)** get a fixed default or a simple transform.
- **173 columns (25%)** have no source and no rule yet. Some are harmless (computed or workers comp fields on an auto line). Some are not.
- **6 of 15 target tables have no source column mapped at all**: Insurer, Insured, InsuredLocation, Contact, Driver, VehicleDriver.

**The biggest holes, seen from the ClaimsXPress side** (details and evidence in part 4):

| # | Hole | Why it matters in ClaimsXPress |
|---|---|---|
| G1 | `PolicyPeriod` is not a target table, but `Claim` and `Coverage` both point at it | Every claim needs a policy period row. The workbook says "system generated" but nothing generates it. The period dates exist in `20_POLICY`. |
| G2 | Insured, InsuredLocation, Insurer, Contact, Driver and VehicleDriver have no source columns | Policies would load without a named insured, address or carrier. `InsuredLocation.ZipCode` is NOT NULL with no default. |
| G3 | Links between vehicle, driver and claimant are blank | `Vehicle.ClaimantID` is NOT NULL and blank. `Claimant.InsuredDriverID` is NOT NULL and blank. |
| G4 | Payments do not say who was paid or which reserve bucket they belong to | `Payment.EntityID` and `Payment.ReserveTypeID` are blank. CXP financial summaries group by reserve type. |
| G5 | Reserves and voids work differently in CXP than the workbook assumes | CXP reserves are a ledger that is summed. A CXP void adds an offsetting payment row. The workbook maps only a void date. |
| G6 | Reference data (jurisdiction, catastrophe, loss type, status, examiner, class code, injury cause) needs crosswalks | Several columns are marked "source" but point at CXP lookup tables that are not loaded by this ETL. |
| G7 | Coverage limits, deductibles and class codes are not targets | CXP checks limits when payments are created. Empty limit tables change how those checks behave. |
| G8 | No plan yet for notes, diaries, documents and correspondence | CXP has full screens and tables for them. The workbook has no target and no source for claim notes. |

## 2. How the ETL moves the data

This part summarizes the design. The reviewer wiki has the longer version.

### 2.1 End to end flow

```mermaid
flowchart LR
  classDef src fill:#fef3c7,stroke:#d97706
  classDef raw fill:#dbeafe,stroke:#2563eb
  classDef stg fill:#ccfbf1,stroke:#0d9488
  classDef wrk fill:#ede9fe,stroke:#7c3aed
  classDef tgt fill:#dcfce7,stroke:#16a34a
  classDef rec fill:#fee2e2,stroke:#dc2626
  classDef ctl fill:#e2e8f0,stroke:#64748b
  A["OOIDA MS Access files<br/>.accdb, about 13GB<br/>2021 migrated data"]:::src -->|"sFTP via CloudOps"| B["SSIS execution host"]:::ctl
  B -->|"extract, no rules"| R["raw.*<br/>exact copy"]:::raw
  R -->|"stamp run_id, batch_id"| G["stg.*<br/>batch controlled"]:::stg
  G -->|"usp_transform_entity"| X["wrk.*<br/>types, nulls, dedupe,<br/>keys, business rules"]:::wrk
  X -->|"usp_load_entity"| D["dbo.*<br/>ClaimsXPress tables"]:::tgt
  D -->|"usp_recon_entity"| C["recon.*<br/>counts, keys, rules"]:::rec
  CT["ctl.pipeline_run<br/>ctl.entity_run<br/>ctl.entity_config"]:::ctl -.->|"status and row counts"| R
  CT -.-> D
  C --> GO{"Go or no go"}:::rec
```

### 2.2 The layers

| Schema | Purpose | Example |
|---|---|---|
| `raw` | Exact snapshot of what was received. Nothing is changed here. | `raw.claim` |
| `stg` | Batch controlled copy, stamped with run and batch ids. | `stg.claim` |
| `wrk` / `trm` | Transformation workspace: type conversion, null handling, deduplication, key lookups, business rules. | `wrk.claimtransformation` |
| `dbo` | The ClaimsXPress target tables. | `dbo.claim` |
| `ctl` | Run and entity status, timestamps, package names, configuration. | `ctl.entity_run` |
| `recon` | Reconciliation metrics and rule results. | `recon.validationresults` |

### 2.3 One entity run

Every entity follows the same six steps, which keeps runs repeatable.

```mermaid
sequenceDiagram
  autonumber
  participant AG as SQL Server Agent
  participant MS as SSIS master package
  participant AC as Access source
  participant DB as SQL Server (raw, stg, wrk)
  participant CX as CXP dbo tables
  participant CT as ctl and recon
  AG->>MS: start job
  MS->>CT: create run_id and batch_id, status RUNNING
  MS->>AC: read entity tables
  AC-->>DB: exact copy into raw.entity
  MS->>DB: move to stg, stamp ids
  MS->>DB: EXEC usp_transform_entity into wrk
  DB->>CX: EXEC usp_load_entity into dbo.entity
  MS->>CT: EXEC usp_recon_entity, save results
  MS->>CT: write status and row counts
  MS-->>AG: success or failure
```

### 2.4 Load order

The order below is inferred from foreign key dependencies in the workbook. It is not taken from a deployed package list, so confirm it against the real master package.

```mermaid
flowchart LR
  classDef l1 fill:#dbeafe,stroke:#2563eb
  classDef l2 fill:#ccfbf1,stroke:#0d9488
  classDef l3 fill:#ede9fe,stroke:#7c3aed
  classDef l4 fill:#dcfce7,stroke:#16a34a
  classDef l5 fill:#fef3c7,stroke:#d97706
  L1["1. Lookup and type tables<br/>CoverageType, ContactType,<br/>PaymentType, ReserveType,<br/>ClaimantType"]:::l1 --> L2["2. Parties<br/>Insurer, Insured,<br/>InsuredLocation,<br/>AddressBook, Contact"]:::l2
  L2 --> L3["3. Policy and assets<br/>Policy, Coverage, Vehicle,<br/>Driver, VehicleDriver"]:::l3
  L3 --> L4["4. Claims<br/>Claim, Claimant,<br/>ClaimantCoverage"]:::l4
  L4 --> L5["5. Financials<br/>Reserve, Payment"]:::l5
```

Notice what is missing from this order: **PolicyPeriod** sits between Policy and Coverage in ClaimsXPress, and no step creates it (see G1).

### 2.5 Load patterns

| Pattern | How it works | Good for |
|---|---|---|
| Full refresh | Truncate the batch rows in the target, load again | Small reference entities, one time conversion, full reruns |
| Insert only batch load | Always insert, tag rows by run or batch | Targets where later logic filters by batch |
| Upsert or merge | Insert new keys, update existing keys | Incremental loads with stable business keys |
| SCD Type 2 (option) | Compare to a dimension by business key, keep history in a history table, merge the latest | Applying only new or changed claims |

The choice between full refresh and incremental is still an open Insurity dependency. Either way, merge and SCD2 need stable business keys. The workbook leaves the `ExternalKey` columns at NULL or whitespace (see G14).

### 2.6 Reconciliation

| Check | What it catches |
|---|---|
| Row counts across raw, stg, wrk and dbo | Rows lost or duplicated between steps |
| Distinct keys and duplicate detection | Missing or repeated business keys |
| Null and duplicate checks on key and mandatory columns | Rows that would fail CXP rules |
| Checksums on payment and reserve amounts (optional) | Silent changes to money columns |
| Rule catalog with severity | Business rule breaks. Critical ones stop the run. |
| Exception tracking | Rejected rows, unmapped coded values, load errors |

Part 4 suggests extra checks that come from how ClaimsXPress itself sums reserves and payments.

### 2.7 What is reported as built (status reports up to Nov 15)

| Component | State |
|---|---|
| Migration strategy, environment, source profiling, technical architecture, SSIS structure, prototype, deployment scripts, UAT delivery plan | Reported done |
| Target model and mapping | In progress (revised end date Oct 23, still open on Nov 15) |
| Pipeline development | In progress |
| QA testing | In progress |
| External key traceability | Open (gap raised to Insurity in August) |
| UAT deployment | Pending, needs sFTP access for the 13GB of source files |
| Handover and sign off | Pending, proposed end of support Dec 18, 2026 |

No source code or package list was reviewed for this document, so statements about what is deployed come from reports, not from the code.

## 3. Mapping comparison: OOIDA source to ClaimsXPress target

### 3.1 Numbers at a glance

Each target column is placed in one of four groups:

- **Source**: filled from a named OOIDA column.
- **Generated**: system generated by the load (keys, audit columns, lookups of other loaded rows).
- **Fixed**: a default value or a small transform written in the workbook rule.
- **Blank**: no source and no rule in the workbook yet.

```mermaid
pie showData title Target columns by origin (692 columns)
  "From a source column" : 81
  "System generated" : 138
  "Fixed default or transform" : 300
  "Blank, no source and no rule" : 173
```

```mermaid
xychart-beta
  title "Columns fed from an OOIDA source column, per target table"
  x-axis ["Policy", "Insurer", "Insured", "InsuredLocation", "AddressBook", "Contact", "Coverage", "Vehicle", "Driver", "VehicleDriver", "Claim", "Claimant", "ClaimantCoverage", "Reserve", "Payment"]
  y-axis "Columns" 0 --> 40
  bar [6, 0, 0, 0, 32, 0, 2, 7, 0, 0, 14, 11, 1, 2, 6]
```

```mermaid
xychart-beta
  title "Blank columns (no source, no rule), per target table"
  x-axis ["Policy", "Insurer", "Insured", "InsuredLocation", "AddressBook", "Contact", "Coverage", "Vehicle", "Driver", "VehicleDriver", "Claim", "Claimant", "ClaimantCoverage", "Reserve", "Payment"]
  y-axis "Columns" 0 --> 70
  bar [0, 36, 23, 11, 0, 1, 2, 7, 3, 2, 19, 62, 2, 0, 5]
```

Text version, one bar per table. `█` source, `▓` generated, `▒` fixed, `·` blank (each bar is 40 characters wide, scaled to that table):

```text
Table              Bar                                       src gen fix blank  total
Policy             ███████████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒    6  10   5     0     21
Insurer            ▓▓▓▓▓▒▒·································    0   5   2    36     43
Insured            ▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒························    0   7   7    23     37
InsuredLocation    ▓▓▓▓▓▓▓▓▓▓▓▓▓▓··························    0   6   0    11     17
AddressBook        █████████████████▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒   32   6  37     0     75
Contact            ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒···    0   7   5     1     13
Coverage           ████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒···    2   8  10     2     22
Vehicle            ███████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒···········    7   8   3     7     25
Driver             ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓·············    0   6   0     3      9
VehicleDriver      ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓················    0   3   0     2      5
Claim              ██████▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒········   14  29  35    19     97
Claimant           ██▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒··········   11  18 145    62    236
ClaimantCoverage   ███▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒······    1   9   1     2     13
Reserve            ██████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒    2   7   5     0     14
Payment            ████▓▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒··    6   9  45     5     65
All tables                                                    81 138 300   173    692
```

### 3.2 Scorecard per target table

"CXP columns" and "NOT NULL" come from the real table definition in the ClaimsXPress repo. Every real column is listed in the workbook, except one on AddressBook (see G12).

| Target | What it is in CXP | CXP columns | NOT NULL | In workbook | Source | Generated | Fixed | Blank | Triggers on the table |
|---|---|---|---|---|---|---|---|---|---|
| `Policy` | Policy header | 21 | 18 | 21 | 6 | 10 | 5 | 0 | none |
| `Insurer` | Carrier or administrator | 43 | 36 | 43 | 0 | 5 | 2 | 36 | none |
| `Insured` | Named insured | 37 | 32 | 37 | 0 | 7 | 7 | 23 | none |
| `InsuredLocation` | Insured site or address | 17 | 15 | 17 | 0 | 6 | 0 | 11 | none |
| `AddressBook` | Every person or business address (claimants, payees, drivers) | 76 | 66 | 75 | 32 | 6 | 37 | 0 | AddressBookUpdate, Rule_Trigger_AddressBook |
| `Contact` | Related contacts on a claimant (attorneys, dependents) | 13 | 10 | 13 | 0 | 7 | 5 | 1 | none |
| `Coverage` | Coverage on a policy period | 22 | 17 | 22 | 2 | 8 | 10 | 2 | none |
| `Vehicle` | Vehicle tied to a claimant | 25 | 24 | 25 | 7 | 8 | 3 | 7 | none |
| `Driver` | Driver (points to AddressBook) | 9 | 8 | 9 | 0 | 6 | 0 | 3 | none |
| `VehicleDriver` | Link between vehicle and driver | 5 | 3 | 5 | 0 | 3 | 0 | 2 | none |
| `Claim` | The claim (loss level) | 97 | 82 | 97 | 14 | 29 | 35 | 19 | ClaimUpdate, Rule_Trigger_Claim |
| `Claimant` | Claimant or feature on the claim (person or vehicle) | 236 | 177 | 236 | 11 | 18 | 145 | 62 | ClaimantUpdate, Rule_Trigger_Claimant |
| `ClaimantCoverage` | Coverage applied to a claimant | 13 | 8 | 13 | 1 | 9 | 1 | 2 | ClaimantCoverageUpdate, Rule_Trigger_ClaimantCoverage |
| `Reserve` | Reserve ledger rows | 14 | 13 | 14 | 2 | 7 | 5 | 0 | Rule_Trigger_Reserve |
| `Payment` | Payment, check or digital payment rows | 65 | 46 | 65 | 6 | 9 | 45 | 5 | none |

### 3.3 Lineage: which OOIDA table feeds which CXP table

Blue boxes are OOIDA source tables that feed columns. Green boxes are CXP tables that receive source data. Red boxes are CXP tables that are in scope but receive **no** source column yet. Dashed amber boxes are source tables named in the workbook that feed nothing yet. Numbers on arrows are column counts.

```mermaid
flowchart LR
  classDef s fill:#dbeafe,stroke:#2563eb
  classDef t fill:#dcfce7,stroke:#16a34a
  classDef z fill:#fee2e2,stroke:#dc2626
  classDef u fill:#fffbeb,stroke:#d97706,stroke-dasharray: 4 3
  S_20_POLICY["20_POLICY"]:::s
  S_25_POLICY_LOCATION["25_POLICY_LOCATION"]:::s
  S_29_30_BUSAUTO_VEHICLE["29_30_BUSAUTO_VEHICLE"]:::s
  S_29_31_BUSAUTO_DIRVERS["29_31_BUSAUTO_DIRVERS"]:::s
  S_29_32_BUSAUTO_DRIVER_VIOLATIONS["29_32_BUSAUTO_DRIVER_VIOLATIONS"]:::s
  S_60_CLAIMANT["60_CLAIMANT"]:::s
  S_70_CLAIM["70_CLAIM"]:::s
  S_72_CLAIM_PAYMENT["72_CLAIM_PAYMENT"]:::s
  S_74_CLAIM_RESERVE["74_CLAIM_RESERVE"]:::s
  T_Policy["Policy<br/>6 of 21 from source"]:::t
  T_Insurer["Insurer<br/>0 of 43 from source"]:::z
  T_Insured["Insured<br/>0 of 37 from source"]:::z
  T_InsuredLocation["InsuredLocation<br/>0 of 17 from source"]:::z
  T_AddressBook["AddressBook<br/>32 of 75 from source"]:::t
  T_Contact["Contact<br/>0 of 13 from source"]:::z
  T_Coverage["Coverage<br/>2 of 22 from source"]:::t
  T_Vehicle["Vehicle<br/>7 of 25 from source"]:::t
  T_Driver["Driver<br/>0 of 9 from source"]:::z
  T_VehicleDriver["VehicleDriver<br/>0 of 5 from source"]:::z
  T_Claim["Claim<br/>14 of 97 from source"]:::t
  T_Claimant["Claimant<br/>11 of 236 from source"]:::t
  T_ClaimantCoverage["ClaimantCoverage<br/>1 of 13 from source"]:::t
  T_Reserve["Reserve<br/>2 of 14 from source"]:::t
  T_Payment["Payment<br/>6 of 65 from source"]:::t
  S_20_POLICY -->|2| T_Coverage
  S_20_POLICY -->|6| T_Policy
  S_25_POLICY_LOCATION -->|17| T_AddressBook
  S_29_30_BUSAUTO_VEHICLE -->|1| T_Claim
  S_29_30_BUSAUTO_VEHICLE -->|7| T_Vehicle
  S_29_31_BUSAUTO_DIRVERS -->|1| T_Claimant
  S_29_32_BUSAUTO_DRIVER_VIOLATIONS -->|1| T_Claimant
  S_60_CLAIMANT -->|15| T_AddressBook
  S_60_CLAIMANT -->|7| T_Claimant
  S_70_CLAIM -->|13| T_Claim
  S_70_CLAIM -->|2| T_Claimant
  S_70_CLAIM -->|1| T_ClaimantCoverage
  S_72_CLAIM_PAYMENT -->|6| T_Payment
  S_74_CLAIM_RESERVE -->|2| T_Reserve
  U_21_POLICY_LINE["21_POLICY_LINE"]:::u
  U_26_POLICY_SUB_LOCATION["26_POLICY_SUB_LOCATION"]:::u
  U_71_CLAIM_PRODUCT["71_CLAIM_PRODUCT"]:::u
  U_99_ADDRESS["99_ADDRESS"]:::u
  U_13_CONSUMER["13_CONSUMER"]:::u
  U_14_01_CONSUMER_NOTES["14_01_CONSUMER_NOTES"]:::u
  U_14_CONSUMER_BOOKS["14_CONSUMER_BOOKS"]:::u
  U_44_CONSUMER_RECEIVABLE["44_CONSUMER_RECEIVABLE"]:::u
  U_05_COMPANY["05_COMPANY"]:::u
  U_06_COMPANY_BOOKS["06_COMPANY_BOOKS"]:::u
  U_07_COMPANY_AGREEMENTS["07_COMPANY_AGREEMENTS"]:::u
  U_08_COMPANY_AGREEMENT_TERMS["08_COMPANY_AGREEMENT_TERMS"]:::u
  U_13_CONSUMER -.->|"named for Insured, no columns"| T_Insured
  U_99_ADDRESS -.->|"named, no columns"| T_AddressBook
  U_21_POLICY_LINE -.->|"named, no columns"| T_Coverage
  U_26_POLICY_SUB_LOCATION -.->|"named, no columns"| T_InsuredLocation
  U_71_CLAIM_PRODUCT -.->|"named, no columns"| T_ClaimantCoverage
  U_05_COMPANY -.->|"no records at source"| T_Insurer
```

The dashed links are my reading of which target each unused source table would feed. They come from the findings log (13_Consumer to Insured, 99_Address linking to consumers, 05_Company empty) and from the table names. Treat them as questions for the lead engineers and architects, not as facts.

Column counts as a matrix (rows are source tables, columns are targets):

| Source table | Policy | AddressBook | Coverage | Vehicle | Claim | Claimant | ClaimantCoverage | Reserve | Payment | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| `20_POLICY` | 6 |  | 2 |  |  |  |  |  |  | **8** |
| `25_POLICY_LOCATION` |  | 17 |  |  |  |  |  |  |  | **17** |
| `29_30_BUSAUTO_VEHICLE` |  |  |  | 7 | 1 |  |  |  |  | **8** |
| `29_31_BUSAUTO_DIRVERS` |  |  |  |  |  | 1 |  |  |  | **1** |
| `29_32_BUSAUTO_DRIVER_VIOLATIONS` |  |  |  |  |  | 1 |  |  |  | **1** |
| `60_CLAIMANT` |  | 15 |  |  |  | 7 |  |  |  | **22** |
| `70_CLAIM` |  |  |  |  | 13 | 2 | 1 |  |  | **16** |
| `72_CLAIM_PAYMENT` |  |  |  |  |  |  |  |  | 6 | **6** |
| `74_CLAIM_RESERVE` |  |  |  |  |  |  |  | 2 |  | **2** |

Two things stand out. First, `29_31_BUSAUTO_DIRVERS` and `29_32_BUSAUTO_DRIVER_VIOLATIONS` (the driver tables) feed **Claimant** columns, while the CXP **Driver** table gets nothing. Second, `70_CLAIM` is the only source of claim level data and `60_CLAIMANT` the only source of claimant level data, so any column those two tables do not have must come from defaults.

### 3.4 Entity by entity

| Target | Source tables | Main source columns | Typical rules and defaults |
|---|---|---|---|
| `Policy` | `20_POLICY` | POL_NO→PolicyNumber, FULL_TERM_PREM→Premium, BROK_CODE→ProducerCode, PROGRAM→ProgramCode, INCEPT_DATE→InceptionDate, RENEWAL_OF_POL_NO→PreviousPolicyNumber | default to NULL or whitestring " " (2); default to 5 (1); default to 'Auto' (1) |
| `Insurer` | none yet | none | default to whitespace (" ") or default to USA (2) |
| `Insured` | none yet | none | default to whitespace (" ") (3); default to NULL or whitespace " " (2); default to "C" (1) |
| `InsuredLocation` | none yet | none | none |
| `AddressBook` | `25_POLICY_LOCATION`, `60_CLAIMANT` | claimant_type→AddressBookTypeCode, ssn_or_fein→TaxID, organization_name→BusinessName, organization_name→AddressBookTypeName, organization_name→VendorName1, individual_first_name→FirstName … | default to NULL (22); default to 0 (13); default to 1 (2) |
| `Contact` | none yet | none | default to 0 (3); default to 51 (1); default to NULL (1) |
| `Coverage` | `20_POLICY` | EFF_DATE→EffectiveDate, EXP_DATE→ExpirationDate | default to 0 (5); default to " " (whitespace) (2); default to NULL (2) |
| `Vehicle` | `29_30_BUSAUTO_VEHICLE` | VIN→VIN, VEH_YEAR→VehicleYear, VEH_MAKE→CustomMake, VEH_MODEL→CustomModel, LIC_PLATE_NUM→LicensePlate, REGISTRATION_STATE→State … | default to whitespace (" ") (3) |
| `Driver` | none yet | none | none |
| `VehicleDriver` | none yet | none | none |
| `Claim` | `29_30_BUSAUTO_VEHICLE`, `70_CLAIM` | claim_number→ClaimNumber, Loss_Date→LossDate, loss_state→JurisdictionID, CLASS_CODE→ClassCode, loss_address_1→InjuryAddress1, loss_address_2→InjuryAddress2 … | default to whitespace (" ") (19); default to 0 (6); default to NULL or whitestring " " (5) |
| `Claimant` | `29_31_BUSAUTO_DIRVERS`, `29_32_BUSAUTO_DRIVER_VIOLATIONS`, `60_CLAIMANT`, `70_CLAIM` | claimant_type→ClaimantTypeID, individual_status→ClaimantStatusID, DEATH_IND→DeathResultOfInjury, drivers_license_state→DriverLicenseState, drivers_license_num→DriverLicense, close_date→ClosedDate … | default to whitespace (" ") (58); default to 0 (48); default to NULL (13) |
| `ClaimantCoverage` | `70_CLAIM` | close_date→ClosedDate | default to NULL (1) |
| `Reserve` | `74_CLAIM_RESERVE` | tran_date→ProcessedDate, current_reserve_adj_amount expense_reserve_adj_amount→ReserveAmount | default to 1 (2); default to " "OOIDAConversion" (1); default to 0 (1) |
| `Payment` | `72_CLAIM_PAYMENT` | check_amount→Amount, check_date→CheckDate, check_number→CheckNumber, check_amount→CheckAmount, void_date→VoidDate, check_memo→Comments | default to 0 (21); default to NULL (16); default to 1 (3) |

The full list of source fed columns is in [Appendix A](#appendix-a-every-column-fed-from-a-source-column).

### 3.5 Transforms written in the workbook

Almost everything is a default or a straight copy. These are the only real transforms:

| Target column | Source | Rule |
|---|---|---|
| `AddressBook.AddressBookTypeCode` | `60_CLAIMANT.claimant_type` | transform "O" to "C", otherwise "I" |
| `Claimant.Litigated` | `60_CLAIMANT.in_suit_checkbox` | transform [Y] to 1, [N] to 0 |
| `Claimant.EmployeeSSNReleaseOnFile` | `60_CLAIMANT.ssn_or_fein` | if it is not NULL then 1 else 0 |

Also worth reading: two source columns feed one target column in `Reserve.ReserveAmount` (current reserve adjustment and expense reserve adjustment), and `Payment.Amount` and `Payment.CheckAmount` both read `check_amount`. See G5.

### 3.6 The target model in ClaimsXPress terms

Parents on the left of each relationship, children on the right. `PolicyPeriod` is shown even though it is not a target, because `Claim` and `Coverage` depend on it. Relationships come from declared foreign keys plus column names that match a table name.

```mermaid
erDiagram
  AddressBook ||--o{ Claimant : "AddressBookID"
  AddressBook ||--o{ Contact : "AddressBookID"
  AddressBook ||--o{ Driver : "AddressBookID"
  Claim ||--o{ Claimant : "ClaimID"
  Claimant ||--o{ ClaimantCoverage : "ClaimantID"
  Claimant ||--o{ Contact : "ClaimantID"
  Claimant ||--o{ Payment : "ClaimantID"
  Claimant ||--o{ Reserve : "ClaimantID"
  Claimant ||--o{ Vehicle : "ClaimantID"
  Coverage ||--o{ ClaimantCoverage : "CoverageID"
  Driver ||--o{ VehicleDriver : "DriverID"
  Insured ||--o{ InsuredLocation : "InsuredID"
  Insured ||--o{ Policy : "InsuredID"
  Insurer ||--o{ Policy : "InsurerID"
  Payment ||--o{ Payment : "PaymentID"
  Policy ||--o{ Claim : "PolicyID"
  Policy ||--o{ PolicyPeriod : "PolicyID"
  PolicyPeriod ||--o{ Claim : "PolicyPeriodID"
  PolicyPeriod ||--o{ Coverage : "PolicyPeriodID"
  Vehicle ||--o{ VehicleDriver : "VehicleID"
```

```mermaid
flowchart TB
  classDef ok fill:#dcfce7,stroke:#16a34a
  classDef no fill:#fee2e2,stroke:#dc2626
  classDef part fill:#fef3c7,stroke:#d97706
  INS["Insurer"]:::part --> POL["Policy"]:::ok
  IND["Insured"]:::part --> POL
  IND --> LOC["InsuredLocation"]:::part
  POL --> PP["PolicyPeriod<br/>NOT A TARGET"]:::no
  PP --> COV["Coverage"]:::ok
  PP --> CLM["Claim"]:::ok
  CLM --> CLT["Claimant"]:::ok
  COV --> CC["ClaimantCoverage"]:::ok
  CLT --> CC
  CLT --> RES["Reserve"]:::ok
  CLT --> PAY["Payment"]:::part
  CLT --> VEH["Vehicle"]:::part
  VEH --> VD["VehicleDriver"]:::part
  DRV["Driver"]:::part --> VD
  ADR["AddressBook"]:::ok --> CLT
  ADR --> DRV
  CLT --> CON["Contact"]:::part
```

Green: receives source data and looks complete. Amber: in scope but with blank key columns or no source. Red: required by the model and not in scope. Which tables are the parents of which is simplified here, use the ER diagram above for the exact relationships.

### 3.7 How ClaimsXPress itself would create the same data

The conversion writes tables directly. ClaimsXPress normally writes through stored procedures that also create child rows. The comparison below uses the procedures behind `ClaimService.SaveNewClaim`, which is what the New Claim screen calls. For an auto claim the line specific procedure is `Claim_Insert_NewClaim_AUTO`.

```mermaid
sequenceDiagram
  autonumber
  participant UI as New Claim screen
  participant WS as ClaimService.SaveNewClaim
  participant P1 as Claim_Insert_NewClaim
  participant P2 as Claim_Insert_Claimant
  participant P3 as Claim_Insert_NewClaim_AUTO
  participant P4 as Claimant_Insert_Coverage
  participant DB as Tables
  UI->>WS: save claim and claimant
  WS->>P1: ClaimBiz then ClaimData
  P1->>DB: INSERT Claim
  P1->>P2: EXEC
  P2->>DB: INSERT AddressBook, Claimant
  P2->>P3: EXEC (auto line)
  P3->>DB: Vehicle, MaterialDamages, Driver, AddressBook
  P2->>P4: EXEC
  P4->>DB: ClaimantCoverage
  P2->>DB: ClaimantICD, custom field values
  DB-->>DB: triggers: audit message, log rows
```

| Table | Written when a claim is created in CXP | In the ETL scope | Comment |
|---|---|---|---|
| `Claim` | yes (insert/update) | **yes** | Mapped |
| `AddressBook` | yes (insert/update) | **yes** | Mapped (claimant, driver and payee addresses) |
| `Claimant` | yes (insert/update) | **yes** | Mapped |
| `UICustomControlValue` | yes (insert/update) | **no** | Custom field values from the screen configuration. Needed only if OOIDA configuration uses custom fields. |
| `ClaimantICD` | yes (delete/insert/update) | **no** | Diagnosis codes. Likely not relevant to auto. |
| `ClaimantCoverage` | yes (delete/insert/update) | **yes** | Mapped |
| `Employment` | yes (insert) | **no** | Workers comp and accident/sickness lines. Likely not relevant. |
| `Property` | yes (insert/update) | **no** | Property lines. Likely not relevant. |
| `Vehicle` | yes (insert/update) | **yes** | Mapped, but `ClaimantID` link is blank |
| `MaterialDamages` | yes (insert) | **no** | Holds vehicle damage, tow, salvage, appraisal values. The Claimant table has `Totaled` flags too. See G9. |
| `Driver` | yes (insert) | **yes** | In scope, no source columns |

## 4. Holes: what ClaimsXPress has that the conversion does not cover

This part answers the question: did we leave out data that has a home in a ClaimsXPress table? I looked from the ClaimsXPress side, in four ways:

1. Every blank or defaulted column in the 15 target tables, compared with the real column definition (NOT NULL, default, computed, foreign key).
2. Every reference table the target tables point at (lookups and parents).
3. Every ClaimsXPress table that hangs off the claim, claimant, payment, policy and party tables and is **not** a target (found through foreign keys and column names), ranked by how many procedures write it.
4. Every question in the workbook notes, matched to the ClaimsXPress column where the answer would be stored.

Severity: **High** means the load can fail or CXP will show wrong money or wrong policy data. **Medium** means data is silently thinner than the business expects. **Low** means likely out of scope for OOIDA, confirm and close.

### 4.1 Gap register

| ID | Severity | Gap | Evidence |
|---|---|---|---|
| G1 | High | `PolicyPeriod` is not a target, but `Claim.PolicyPeriodID` and `Coverage.PolicyPeriodID` need it | Workbook says "system generated" for both. `PolicyPeriod` has 32 columns, 23 NOT NULL (inception, expiration, jurisdiction, deductible type and others). Period dates exist in `20_POLICY` (`INCEPT_DATE`, `EFF_DATE`, `EXP_DATE`). |
| G2 | High | Six target tables have no source columns: Insured, InsuredLocation, Insurer, Contact, Driver, VehicleDriver | Insured: 23 blank columns including names and address. Insurer: 36 blank. InsuredLocation: 11 blank, `ZipCode` is NOT NULL with no default. Findings log says `13_CONSUMER` feeds Insured and `99_ADDRESS` links to it, but no column rows exist. |
| G3 | High | Links between claimant, vehicle and driver are blank | `Vehicle.ClaimantID` NOT NULL, blank. `Claimant.InsuredDriverID` and `InsuredDriverTypeID` NOT NULL, blank. `VehicleDriver` dates blank. The Nov 2026 relationship rules (claimant to vehicle, vehicle to driver) are not yet in the workbook. |
| G4 | High | Payments do not identify the payee or the reserve bucket | `Payment.EntityID` and `Payment.ReserveTypeID` are blank and NOT NULL (they fall back to a database default). Workbook note: "ask OOIDA if they have any entities used on Payments". |
| G5 | High | Reserve and void behavior differs from what the workbook assumes | `Reserve` rows are summed by CXP (`SUM(ReserveAmount)` in the reserve total procedures). A CXP void stamps the original row and inserts a second, offsetting row linked by `LinkedPaymentID`. The workbook maps only `void_date` to `VoidDate`, and defaults `PaymentMethodID` to 10 (check). |
| G6 | High | Reference data and crosswalks | Columns marked "source" point at CXP lookups not loaded here: `JurisdictionID` (from `loss_state`), `CatastropheID`, `LossTypeID`, `ClaimantStatusID`. `ExaminerCode`, `ClassCodeID`, `InjuryCauseID` are blank or generated. RAID items 12 and 13 (coded values, CXP configuration) are still open. |
| G7 | Medium | `CoverageLimit`, `CoverageDeductible` and `PolicyClassCode` are not targets | CXP reads `CoverageLimit` when creating a payment and has reserve type flags that enforce coverage limits. `21_POLICY_LINE` is named in the workbook but feeds nothing. |
| G8 | Medium | No plan for notes, diaries, documents, correspondence and mail | CXP tables `Notepad`, `Diary`, `Attachment`, `ScannedAttachment`, `Correspondence`, `Mail`. No target and no source in the workbook. `Reserve.NotepadID` is defaulted to NULL. |
| G9 | Medium | Vehicle damage detail has no home | The auto line procedure in CXP creates a `MaterialDamages` row with the claimant (tow, salvage, total loss values). Workbook defaults the `Claimant.Totaled` columns and asks OOIDA whether they exist. |
| G10 | Medium | Defaults hide data that CXP can store | Denial, reopen, totaled, closing code, claim source, injury cause, notice date, ISO type of loss, examiner. The workbook notes ask OOIDA for all of them. No answers are recorded. |
| G11 | High | Columns that will fail the load as written | `Contact.DependentBirthOrderID` is NOT NULL with a foreign key and no default, workbook says "default to NULL". `AddressBook.DependencyExtentID` is NOT NULL, no default, missing from the workbook. `InsuredLocation.ZipCode` as in G2. |
| G12 | Medium | Triggers and history tables | `Claim`, `Claimant`, `ClaimantCoverage`, `Reserve`, `AddressBook` have audit triggers. Update triggers write row history to Log tables. Bulk loads will fire them. |
| G13 | Medium | Direct table loads skip what CXP procedures also create | Custom field rows (`UICustomControlValue`), `ClaimantICD`, line specific rows such as `MaterialDamages`. |
| G14 | Medium | Business keys for reruns | `ExternalKey` columns exist on several target tables and are defaulted to NULL or whitespace. The August status report raised an External Key gap that is still open. |
| G15 | Medium | Roll up values | `Claimant.TotalGrossIncurred` is NOT NULL and blank. It is an entered value in CXP, passed in by the update procedures, and I found no procedure that recomputes it from payments and reserves. |
| G16 | Medium | Source tables named but not used | `71_CLAIM_PRODUCT`, `26_POLICY_SUB_LOCATION`, `99_ADDRESS`, `13_CONSUMER`, `14_CONSUMER_BOOKS`, `44_CONSUMER_RECEIVABLE` and the company tables feed no column. |
| G17 | Low | Line specific and regulatory tables | `Employment`, `Property`, `Froi`, `Sroi`, `Osha`, `Medicare`, `ManagedCare` and others exist for workers comp, property and reporting. Probably not needed for OOIDA truck and auto claims, but nobody has written that down. |

```mermaid
pie showData title Gaps by severity
  "High" : 7
  "Medium" : 9
  "Low" : 1
```

### 4.2 Map of the holes

Left: tables the ETL fills. Right: ClaimsXPress tables that depend on them or sit next to them and are not filled. Solid arrows are parent to child. Red boxes are high severity.

```mermaid
flowchart LR
  classDef ok fill:#dcfce7,stroke:#16a34a
  classDef hi fill:#fee2e2,stroke:#dc2626
  classDef md fill:#fef3c7,stroke:#d97706
  classDef lo fill:#f1f5f9,stroke:#94a3b8
  subgraph ETL["Filled by the ETL"]
    Policy:::ok
    Coverage:::ok
    Claim:::ok
    Claimant:::ok
    ClaimantCoverage:::ok
    Reserve:::ok
    Payment:::ok
    Vehicle:::ok
    AddressBook:::ok
  end
  subgraph GAP["Not filled"]
    PolicyPeriod:::hi
    CoverageLimit:::md
    CoverageDeductible:::md
    PolicyClassCode:::md
    Payee:::hi
    PaymentAdditionalPayee:::md
    MaterialDamages:::md
    Notepad:::md
    Diary:::md
    Attachment:::md
    Correspondence:::md
    LossTime:::lo
    Employment:::lo
    Froi_Sroi:::lo
  end
  Policy --> PolicyPeriod
  PolicyPeriod --> Coverage
  PolicyPeriod --> Claim
  Coverage --> CoverageLimit
  Coverage --> CoverageDeductible
  Policy --> PolicyClassCode
  Payment --> Payee
  Payment --> PaymentAdditionalPayee
  Claimant --> MaterialDamages
  Vehicle --> MaterialDamages
  Claim --> Notepad
  Claimant --> Diary
  Claimant --> Attachment
  Claimant --> Correspondence
  Claimant --> LossTime
  Claimant --> Employment
  Claimant --> Froi_Sroi
```

### 4.3 The high severity gaps in detail

#### G1. PolicyPeriod is missing from the model

In ClaimsXPress a policy has one or more **periods**, and coverage lives on a period. The relationship is `Policy → PolicyPeriod → Coverage`, and `Claim` also points at `PolicyPeriod`. In the workbook, `Policy` has 21 columns and `Coverage` has 22, but there is no `PolicyPeriod` sheet, and both child tables mark `PolicyPeriodID` as system generated.

- ClaimsXPress screens that edit periods: `PolicyPeriodEditor`, `PolicyRenewal`. The renewal service writes `PolicyPeriod`, `CoverageLimit` and `CoverageDeductible` together.
- `PolicyPeriod` NOT NULL columns include `InceptionDate`, `ExpirationDate`, `JurisdictionID`, `BrokerID`, `DeductibleTypeID`, `OrganizationStructureID`, `OrganizationID` and the accident and disease limits.
- The dates are available: `Coverage.EffectiveDate` and `ExpirationDate` already read `20_POLICY.EFF_DATE` and `EXP_DATE`, and `Policy.InceptionDate` reads `INCEPT_DATE`.

**What to do:** add `PolicyPeriod` as a target (one row per OOIDA policy term), place it between Policy and Coverage in the load order, and map `Claim.PolicyPeriodID` and `Coverage.PolicyPeriodID` to it. Ask the lead engineers and architects whether this is already handled in the transform code and just missing from the workbook.

#### G2 and G11. Parties have no source and some columns will fail

| Table | Columns | Blank | Blank and NOT NULL | Notable blanks |
|---|---|---|---|---|
| `Insured` | 37 | 23 | names, address, phone (all NOT NULL with defaults) | `InsuredName1`, `LastName`, `Address1`, `City`, `State`, `ZipCode` |
| `InsuredLocation` | 17 | 11 | **`ZipCode` has no default** | `LocationDesc`, `Address1`, `City`, `State`, `ZipCode` |
| `Insurer` | 43 | 36 | 29 with defaults | `InsurerCode`, `InsurerName1`, address, `TaxID` |
| `Contact` | 13 | 1 | `DependentBirthOrderID` rule is NULL, column is NOT NULL | `Comments` |
| `Driver` | 9 | 3 | `Included`, `Unlisted` have defaults | |

Facts from the real table scripts:

- `Insured.LastFirstName` and `Insured.InsuredTypeName` look blank in the workbook but are **computed columns** in CXP. They are not a gap. The same is true of the formatted address columns.
- `Contact.DependentBirthOrderID` is `NOT NULL` and has a foreign key to `DependentBirthOrder`. The workbook says "default to NULL". Loading NULL fails. Use a valid value (and check that value exists in `DependentBirthOrder`).
- `AddressBook.DependencyExtentID` is `NOT NULL` with no default and is the one column of `AddressBook` that the workbook does not list. `Contact.DependencyExtentID` is defaulted to 0 in the workbook, so 0 is probably the right value here too.
- `InsuredLocation.ZipCode` is `NOT NULL` with no default. It is not mapped yet.

The findings log says Insured data exists in `13_CONSUMER`, the company and broker tables are empty, and `99_ADDRESS` and `99_PHONE` can be linked to consumers. Those decisions are not yet in the column rows. Also decide where the **Insurer** row comes from: `05_COMPANY` has no records, but `Policy.InsurerID` is NOT NULL and needs a carrier row. A single constant row for the OOIDA carrier may be enough.

#### G3. The vehicle, driver and claimant links

- `Vehicle.ClaimantID` is NOT NULL and blank in the workbook. CXP ties a vehicle to a claimant row, not to the policy.
- `Claimant.InsuredDriverID` and `InsuredDriverTypeID` are NOT NULL and blank. The workbook notes ask OOIDA about driver information "linked into the Policy".
- `Driver` points at `AddressBook` and has no source columns. The OOIDA driver tables `29_31_BUSAUTO_DIRVERS` and `29_32_BUSAUTO_DRIVER_VIOLATIONS` feed **Claimant** columns instead, so driver identity ends up on the claimant, not in `Driver` and `VehicleDriver`.
- The Nov 2026 relationship rules (claimant to vehicle for multiple vehicles, vehicle to driver for multiple drivers) need column level rows to become real.

#### G4. Payments without a payee or reserve bucket

`Payment.EntityID` and `PayeeTypeCode` identify who is paid. `Payment.ReserveTypeID` says which reserve bucket the payment reduces. Both columns exist in the workbook, with no source and no rule for `EntityID` and `ReserveTypeID`. CXP depends on them:

- The financial summary view builds one row per claimant and reserve type and reads paid, pending and recovered amounts from `Payment`.
- `PaymentType` points at a `ReserveType` (286 default payment types, 150 reserve types).
- Payment creation reads `UserReserveTypeLimits`, `CoverageLimit` and `ClaimantCoverage`.

**What to do:** decide how an OOIDA payment gets its reserve type (probably from the payment type or coverage code the workbook note already asks for), and how the payee is stored (an `AddressBook` row per payee, plus `Payee` rows used by check processing).

#### G5. Reserves are a ledger, and voids are two rows

```mermaid
flowchart LR
  subgraph RES["Reserve in CXP (ledger)"]
    R1["row: +10,000 set reserve"] --> R2["row: +2,000 increase"] --> R3["row: -12,000 balance on close"]
    R3 --> SUM["current reserve = SUM(ReserveAmount)"]
  end
  subgraph PAY["Void in CXP"]
    P1["original payment<br/>VoidDate set<br/>LinkedPaymentID set"] --- P2["new offsetting row<br/>PaymentMethod = Void<br/>amount x multiplier<br/>LinkedPaymentID = original"]
  end
```

What the ClaimsXPress code shows:

- `Reserve_Select_CurrentAggregateTotal` and `Reserve_Select_CurrentIncidentTotal` use `SUM(r.ReserveAmount)`. Each reserve row is a **transaction**, not a balance.
- Closing a claim runs `Reserve_Insert_CloseAccount`, which inserts balancing reserve rows (it uses the reserve type id plus 90) so the outstanding amount becomes zero. That implies the reserve type table carries matching balancing types, so check them when loading `ReserveType`.
- OOIDA `74_CLAIM_RESERVE` provides `current_reserve_adj_amount` and `expense_reserve_adj_amount`, which are also adjustments. That fits the ledger, **if** every adjustment row is loaded and the sums per claimant and reserve type match. The workbook maps the two source columns into one target column, so the transform has to split them into separate rows by reserve type (loss and expense), and `ReserveTypeID` is still "system generated".
- `Payment_Update_Void` stamps `VoidDate` and `LinkedPaymentID` on the original payment **and** inserts a new payment row with the void payment method. The workbook maps `72_CLAIM_PAYMENT.void_date` only to `VoidDate` and defaults `PaymentMethodID` to 10 (check) for all rows. A voided check loaded that way would count as paid unless the offsetting row exists.

**What to do:** ask the lead engineers and architects how voids, stops and closing balances are represented in the transform. Add reconciliation checks that compare, per claimant and reserve type, the sum of loaded `Reserve.ReserveAmount` with OOIDA outstanding, and the sum of loaded `Payment.Amount` (voids included) with OOIDA paid. This is a reading of the procedure code, not a test run. Confirm it against a sample claim in the CXP QA database.

#### G6. Reference data and crosswalks

Columns where the mapping says "source" but the value must be translated to a CXP id:

| Target column | Source | CXP reference table | Default rows in CXP scripts | Comment |
|---|---|---|---|---|
| `Claim.JurisdictionID` | `70_CLAIM.loss_state` | `Jurisdiction` | 56 | State code to jurisdiction id. No transform rule written. |
| `Claim.CatastropheID` | `70_CLAIM.catastrophe` | `Catastrophe` | none | Parent table is not loaded by the ETL. Rows must exist or the id must be defaulted. |
| `Claimant.LossTypeID` | `70_CLAIM.type_of_loss` | `LossType` | 14 | Needs a crosswalk to the 14 CXP loss types. |
| `Claimant.ClaimantStatusID` | `60_CLAIMANT.individual_status` | `ClaimStatus` | 4 (Open, Re-Open, Delete, Closed) | OOIDA statuses must map to these four. |
| `Claimant.ClaimantTypeID` | `60_CLAIMANT.claimant_type` | `ClaimantType` | 20 | This is one of the five lookups the ETL loads, still waiting on OOIDA configuration. |

Other lookups that the target tables require, and how the workbook treats them:

| Reference table | Default rows | Used by | Workbook treatment |
|---|---|---|---|
| InjuryCause | 200 | Claim, ClaimantCoverage | blank |
| ClassCode | 510 | Claim, Coverage | generated, but OOIDA gave no class codes |
| Users (examiner, adjuster) | 3 | Claim.ExaminerCode | generated |
| ClaimSource | 5 | Claim | default 0 |
| ReportingLocation | none | Claim | default 0 |
| ISOTypeOfLoss | 1,848 | ClaimantCoverage | default NULL |
| ReopenedReason / DeniedReason / ClosingCode | 4 / 30 / 7 | Claimant | default 0 |
| PaymentMethod | 15 | Payment | default 10 (check) |
| SuspensionReason / NetworkService / LumpSumSettlement | 20 / 3 / 7 | Payment | defaults 1 / 2 / 1 |

CXP application configuration for OOIDA was due at the end of September and is still open (RAID 12 and 13). The lookups in this part change as configuration completes, so the crosswalks should be driven by configuration tables in `ctl`, not hard coded in the transform.

### 4.4 ClaimsXPress tables that hang off the converted data and are not targets

Found from foreign keys and column names. "Writer procs" is how many ClaimsXPress stored procedures write the table, a rough measure of how much the product uses it. "Child of" lists which converted tables it hangs off.

```mermaid
xychart-beta
  title "Unconverted tables that hang off converted data, by group"
  x-axis ["Policy", "Payments", "Vehicle", "Notes", "Claim handling", "Workers comp"]
  y-axis "Tables" 0 --> 22
  bar [7, 7, 3, 8, 7, 20]
```

**Policy and coverage** (priority: High to Medium). Needed to describe what was covered and under what limits. PolicyPeriod is required by the model (G1).

| Table | Writer procs | Child of | Columns | Written by web methods |
|---|---|---|---|---|
| `PolicyPeriod` | 6 | Policy | 32 | 4 |
| `CoverageLimit` | 5 | Coverage | 11 | 4 |
| `CoverageDeductible` | 5 | Coverage | 11 | 4 |
| `PolicyClassCode` | 5 | Policy | 10 | 6 |
| `PolicyPeriodDriver` | 4 | Driver | 10 | 3 |
| `VehicleGaragingAddress` | 2 | Vehicle | 18 | 2 |
| `ExcessLimit` | 4 | AddressBook, Coverage | 21 | 3 |

**Payments and payees** (priority: High to Medium). Check printing and payee handling read `Payee`. Multiple payee checks use `PaymentAdditionalPayee`. The workbook note asks whether OOIDA has checks with multiple payees.

| Table | Writer procs | Child of | Columns | Written by web methods |
|---|---|---|---|---|
| `Payee` | 4 | Insured, Insurer, Payment | 43 | 3 |
| `PaymentAdditionalPayee` | 2 | Payment | 7 | 3 |
| `PaymentAuthorization` | 2 | Payment | 5 | 2 |
| `DeductibleRecoveryPayment` | 3 | Payment | 13 | 0 |
| `AutoPayment` | 4 | Claimant | 31 | 4 |
| `Withholding` | 2 | AddressBook, Claimant | 15 | 2 |
| `Lien` | 5 | AddressBook, Claimant | 20 | 5 |

**Vehicle and damage** (priority: Medium). The auto line procedure creates a `MaterialDamages` row with the claimant in CXP (G9).

| Table | Writer procs | Child of | Columns | Written by web methods |
|---|---|---|---|---|
| `MaterialDamages` | 2 | Claimant, Vehicle | 54 | 3 |
| `VehicleAssignment` | 6 | Claim, Claimant | 18 | 3 |
| `Appraisals` | 1 | Claimant | 25 | 1 |

**Notes, diaries and documents** (priority: Medium). Everyday adjuster work. No target and no source named for claim notes (G8).

| Table | Writer procs | Child of | Columns | Written by web methods |
|---|---|---|---|---|
| `Notepad` | 4 | Claim, Claimant, ClaimantCoverage | 15 | 8 |
| `Diary` | 7 | Claimant, ClaimantCoverage | 16 | 6 |
| `Attachment` | 12 | Claimant | 27 | 13 |
| `ScannedAttachment` | 10 | Claimant | 23 | 14 |
| `ScannedPayment` | 5 | Claimant, Payment | 47 | 4 |
| `Correspondence` | 6 | Claimant | 20 | 3 |
| `Mail` | 8 | Claimant | 20 | 7 |
| `ClaimFlags` | 3 | Claim | 9 | 3 |

**Claim handling and status history** (priority: Medium). Only needed if OOIDA tracks them. Ask.

| Table | Writer procs | Child of | Columns | Written by web methods |
|---|---|---|---|---|
| `ClaimISOKeys` | 4 | Claim | 23 | 4 |
| `ClaimVerification` | 5 | Claimant | 11 | 6 |
| `LossTime` | 4 | Claimant, Payment | 20 | 4 |
| `Litigation` | 4 | Claimant | 17 | 4 |
| `Subrogation` | 3 | Claimant | 35 | 2 |
| `ADR` | 3 | Claimant | 12 | 3 |
| `SpecialHandling` | 4 | Insured, Policy | 54 | 4 |

**Workers comp, medical and regulatory** (priority: Low). Workers comp style features. Probably not relevant to OOIDA.

| Table | Writer procs | Child of | Columns | Written by web methods |
|---|---|---|---|---|
| `Employment` | 4 | Claimant | 65 | 3 |
| `Froi` | 11 | Claimant | 133 | 4 |
| `Sroi` | 9 | Claimant | 106 | 4 |
| `Osha` | 2 | Claimant | 11 | 2 |
| `Medicare` | 7 | Claimant | 56 | 4 |
| `ManagedCare` | 2 | Claimant | 28 | 2 |
| `ManagedCareEnhanced` | 2 | Claimant | 16 | 2 |
| `BillReviewHeader` | 2 | Claimant | 26 | 1 |
| `BillReviewDetail` | 2 | Claimant, Payment | 30 | 1 |
| `PharmacyBillHeader` | 2 | Claimant | 57 | 0 |
| `PharmacyBillDetail` | 3 | Payment | 47 | 1 |
| `PermanentImpairment` | 2 | Claimant | 13 | 2 |
| `InjuredBodyParts` | 3 | Claimant | 10 | 3 |
| `ConcurrentEmployer` | 3 | Claimant | 21 | 3 |
| `TimeSheet` | 6 | Claimant, Payment | 20 | 5 |
| `ContactEmployer` | 2 | Claimant | 53 | 2 |
| `ContactEmployee` | 2 | Claimant | 44 | 2 |
| `ContactPhysician` | 2 | Claimant | 21 | 2 |
| `ClaimCoveredPerson` | 3 | Claimant | 8 | 3 |
| `Benefits` | 3 | Claim | 36 | 3 |

The grouping and the priority are my judgment based on what OOIDA does (truck and business auto claims) and on what the workbook asks. They are meant to start the conversation, not close it.

### 4.5 The workbook questions, matched to the ClaimsXPress column

The mapping workbook has open questions for OOIDA. For each, this is where the answer would be stored in ClaimsXPress and how the workbook treats that column today.

| Question to OOIDA (shortened) | ClaimsXPress column | Workbook treatment |
|---|---|---|
| Class code and sub class code | Claim.ClassCode, Claim.ManualClassCode, Claim.ManualSubClassCode | `Claim.ClassCode` source: 29_30_BUSAUTO_VEHICLE.CLASS_CODE; `Claim.ManualClassCode` generated: System Generated; `Claim.ManualSubClassCode` generated: System Generated |
| Examiner or examiner code | Claim.ExaminerCode, ClaimantCoverage.ExaminerCode | `Claim.ExaminerCode` generated: System Generated; `ClaimantCoverage.ExaminerCode` generated: System Generated |
| Claim processor | no matching column found (likely a Users link) | n/a |
| Injury cause description or code | Claim.InjuryCauseID, ClaimantCoverage.InjuryCauseID | `Claim.InjuryCauseID` other: blank; `ClaimantCoverage.InjuryCauseID` other: blank |
| Claim source | Claim.ClaimSourceID | `Claim.ClaimSourceID` other: default to 0 |
| Notice date | Claim.NoticeDate | `Claim.NoticeDate` other: blank |
| Jurisdiction branch office or location | Claim.JurisdictionBranchOfficeCode | `Claim.JurisdictionBranchOfficeCode` other: blank |
| Reporting location | Claim.ReportingLocationID | `Claim.ReportingLocationID` generated: System Generated -- default to 0 |
| Claim denials | Claimant.Denied, DeniedDate, DeniedReasonID | `Claimant.Denied` other: default to 0; `Claimant.DeniedDate` other: blank; `Claimant.DeniedReasonID` other: default to 0 |
| Reopen date and reasons | Claimant.ReopenedDate, ReopenedReasonID | `Claimant.ReopenedDate` other: blank; `Claimant.ReopenedReasonID` other: default to 0 |
| Vehicle totaled: yes or no, date, comments | Claimant.Totaled, TotaledDate, TotaledComments | `Claimant.Totaled` other: default to 0; `Claimant.TotaledDate` other: blank; `Claimant.TotaledComments` other: blank |
| ISO type of loss | ClaimantCoverage.ISOTypeOfLossID | `ClaimantCoverage.ISOTypeOfLossID` other: default to NULL |
| Claim status code (open, closed, reopened) | ClaimantCoverage.StatusID, Claimant.ClaimantStatusID | `ClaimantCoverage.StatusID` other: blank; `Claimant.ClaimantStatusID` source: 60_CLAIMANT.individual_status |
| Driver and driver type linked to the policy | Claimant.InsuredDriverID, InsuredDriverTypeID, Driver table | `Claimant.InsuredDriverID` other: blank; `Claimant.InsuredDriverTypeID` other: blank |
| Payment types (glass, loss, medical, collision, expense, indemnity) | PaymentType.PaymentTypeID, Payment.PaymentTypeID | `Payment.PaymentTypeID` generated: System Generated |
| Payment entities, organization and individual payees, multiple payees | Payment.EntityID, PayeeTypeCode, PaymentAdditionalPayee | `Payment.EntityID` other: blank; `Payment.PayeeTypeCode` other: default to C |
| Check due date | Payment.DueDate | `Payment.DueDate` other: blank |
| Reserve type captured by OOIDA | Reserve.ReserveTypeID, Payment.ReserveTypeID | `Reserve.ReserveTypeID` generated: System Generated; `Payment.ReserveTypeID` other: blank |
| Loss time payments | Claim.LossTime, LossTime table | `Claim.LossTime` generated: System Generated |
| Coverage, ISO subline, ASLOB | Coverage.CoverageTypeID, ISOSublineCode, ASLOBCode | `Coverage.CoverageTypeID` generated: System Generated; `Coverage.ISOSublineCode` other: blank; `Coverage.ASLOBCode` other: blank |
| Other claimant addresses | AddressBook (more rows per claimant), Contact | n/a |
| Contact types and comments | Contact.ContactTypeID, Contact.Comments | `Contact.ContactTypeID` other: default to 51; `Contact.Comments` other: blank |

Every question has a ClaimsXPress column behind it, so none of the questions is academic. The answers decide whether the column gets real data or a default. No answers are recorded in the material I reviewed. Check the RAID log and the follow up list.

### 4.6 Behaviors in ClaimsXPress that the load has to respect

**Triggers.** These fire on the tables the ETL writes:

| Table | Trigger | Fires on | What it does |
|---|---|---|---|
| `Claim` | `ClaimUpdate` | UPDATE | Writes column level history to the matching Log table with dynamic SQL |
| `Claim` | `Rule_Trigger_Claim` | INSERT | Builds an XML audit message and calls `rules.Rules_Send_AuditData` |
| `Claimant` | `ClaimantUpdate` | UPDATE | Writes column level history to the matching Log table with dynamic SQL |
| `Claimant` | `Rule_Trigger_Claimant` | INSERT, UPDATE | Builds an XML audit message and calls `rules.Rules_Send_AuditData` |
| `ClaimantCoverage` | `ClaimantCoverageUpdate` | INSERT, UPDATE | Writes column level history to the matching Log table with dynamic SQL |
| `ClaimantCoverage` | `Rule_Trigger_ClaimantCoverage` | INSERT, UPDATE | Builds an XML audit message and calls `rules.Rules_Send_AuditData` |
| `Reserve` | `Rule_Trigger_Reserve` | INSERT, UPDATE | Builds an XML audit message and calls `rules.Rules_Send_AuditData` |
| `AddressBook` | `AddressBookUpdate` | UPDATE | Writes column level history to the matching Log table with dynamic SQL |
| `AddressBook` | `Rule_Trigger_AddressBook` | UPDATE | Builds an XML audit message and calls `rules.Rules_Send_AuditData` |

Decide whether to disable these triggers during the load, and what audit history the business expects for converted claims. If the load inserts and then updates, the update triggers write extra history rows.

**Computed columns.** `Insured.LastFirstName`, `Insured.InsuredTypeName` and the formatted address columns are computed and persisted. Do not load them.

**Defaults.** CXP has database defaults on many NOT NULL columns, which is why most blanks do not break the load. The risk is that defaults give "0" or empty text where the business expects real data (G10).

**Procedures with side effects.** ClaimsXPress writes claims through procedures that also create child rows. A direct table load must create the rows the screens expect, or accept that those screens show blank data for converted claims (G13).

**Aggregate views.** Claim summary screens use views over `Payment`, `Reserve` and `ReserveType`. The reconciliation should compare against those views for a sample of claims, not only against row counts.

## 5. Suggested next steps and questions

### 5.1 Questions for the lead engineers and architects

1. Is `PolicyPeriod` already created in the transform code? If not, who owns adding it and where in the load order does it go (G1)?
2. Where do Insured, InsuredLocation and Insurer rows come from? Is there a single constant row for the OOIDA carrier (G2)?
3. How is the vehicle to claimant link and the driver link built for claims with several vehicles and drivers (G3)?
4. How does a payment get its payee and reserve type (G4)?
5. How are voids, stops and closing reserve balances represented in the load, and does reconciliation compare against CXP summary results (G5)?
6. What crosswalk tables exist for jurisdiction, catastrophe, loss type, status, class code, injury cause and examiner, and who maintains them (G6)?
7. Are coverage limits and deductibles needed, and do we convert them from `21_POLICY_LINE` (G7)?
8. Is a notes, diary and document migration in scope or confirmed out of scope (G8)?
9. What is the decision on triggers and history during the load (G12)?
10. Where is `ExternalKey` populated, and how are reruns keyed (G14)?

### 5.2 Suggested order of work

```mermaid
flowchart LR
  classDef a fill:#fee2e2,stroke:#dc2626
  classDef b fill:#fef3c7,stroke:#d97706
  classDef c fill:#dcfce7,stroke:#16a34a
  A1["Fix load blockers<br/>G11, G2 ZipCode,<br/>Contact and AddressBook defaults"]:::a --> A2["Add PolicyPeriod<br/>G1"]:::a --> A3["Parties and links<br/>G2, G3"]:::a --> A4["Money semantics<br/>G4, G5, G15"]:::b --> A5["Reference crosswalks<br/>G6, G10"]:::b --> A6["Policy detail, notes,<br/>documents<br/>G7, G8, G9"]:::c --> A7["Confirm out of scope<br/>G17"]:::c
```

### 5.3 Extra reconciliation checks worth adding

| Check | Why |
|---|---|
| Every loaded `Claim.PolicyPeriodID` and `Coverage.PolicyPeriodID` resolves to a `PolicyPeriod` row | G1 |
| Every loaded `Vehicle` has a `ClaimantID` that exists | G3 |
| Sum of `Reserve.ReserveAmount` per claimant and reserve type equals OOIDA outstanding | G5 |
| Sum of `Payment.Amount` per claimant, voids included, equals OOIDA paid | G5 |
| Count of payments with `VoidDate` equals count of offsetting rows (or the decided alternative) | G5 |
| Count of rows in each lookup with id 0 or the default, per column | G6, G10 |
| No NOT NULL column received an explicit NULL | G11 |
| Trigger generated history row counts match the decision taken | G12 |
| Sample 20 claims: open them in the CXP UI and compare with OOIDA | G13 |

## 6. Appendix

### Appendix A. Every column fed from a source column

| Source | Target | Rule |
|---|---|---|
| `20_POLICY.POL_NO` | `Policy.PolicyNumber` | straight copy |
| `20_POLICY.FULL_TERM_PREM` | `Policy.Premium` | straight copy |
| `20_POLICY.BROK_CODE` | `Policy.ProducerCode` | straight copy |
| `20_POLICY.PROGRAM` | `Policy.ProgramCode` | straight copy |
| `20_POLICY.INCEPT_DATE` | `Policy.InceptionDate` | straight copy |
| `20_POLICY.RENEWAL_OF_POL_NO` | `Policy.PreviousPolicyNumber` | straight copy |
| `60_CLAIMANT.claimant_type` | `AddressBook.AddressBookTypeCode` | transform "O" to "C", otherwise "I" |
| `60_CLAIMANT.ssn_or_fein` | `AddressBook.TaxID` | straight copy |
| `60_CLAIMANT.organization_name` | `AddressBook.BusinessName` | straight copy |
| `60_CLAIMANT.organization_name` | `AddressBook.AddressBookTypeName` | straight copy |
| `60_CLAIMANT.organization_name` | `AddressBook.VendorName1` | straight copy |
| `60_CLAIMANT.individual_first_name` | `AddressBook.FirstName` | straight copy |
| `60_CLAIMANT.individual_middle_name` | `AddressBook.MiddleName` | straight copy |
| `60_CLAIMANT.individual_last_name` | `AddressBook.LastName` | straight copy |
| `60_CLAIMANT.TRIM(individual_last_name)+", "+TRIM(individual_first_name)` | `AddressBook.LastFirstName` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_1` | `AddressBook.Address1` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_2` | `AddressBook.Address2` | straight copy |
| `25_POLICY_LOCATION.CITY` | `AddressBook.City` | straight copy |
| `25_POLICY_LOCATION.STATE` | `AddressBook.State` | straight copy |
| `25_POLICY_LOCATION.ZIP` | `AddressBook.ZipCode` | straight copy |
| `25_POLICY_LOCATION.COUNTY` | `AddressBook.County` | straight copy |
| `60_CLAIMANT.EMAIL_ADDRESS` | `AddressBook.Email` | straight copy |
| `60_CLAIMANT.individual_birth_date` | `AddressBook.BirthDate` | straight copy |
| `60_CLAIMANT.individual_gender` | `AddressBook.GenderCode` | straight copy |
| `60_CLAIMANT.drivers_license_num` | `AddressBook.DriverLicenseNumber` | straight copy |
| `60_CLAIMANT.drivers_license_state` | `AddressBook.DriverLicenseState` | straight copy |
| `60_CLAIMANT.drivers_license_exp_date` | `AddressBook.DriverLicenseExpirationDate` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_1` | `AddressBook.MailingAddress1` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_2` | `AddressBook.MailingAddress2` | straight copy |
| `25_POLICY_LOCATION.CITY` | `AddressBook.MailingCity` | straight copy |
| `25_POLICY_LOCATION.STATE` | `AddressBook.MailingState` | straight copy |
| `25_POLICY_LOCATION.ZIP` | `AddressBook.MailingZipCode` | straight copy |
| `25_POLICY_LOCATION.COUNTY` | `AddressBook.MailingCounty` | straight copy |
| `25_POLICY_LOCATION.COUNTRY` | `AddressBook.Country` | straight copy |
| `25_POLICY_LOCATION.COUNTRY` | `AddressBook.MailingCountry` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_1+CITY+STATE+ZIP` | `AddressBook.InlineFormattedAddress` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_1+CITY+STATE+ZIP` | `AddressBook.FormattedAddress` | straight copy |
| `25_POLICY_LOCATION.ADDRESS_LINE_1+CITY+STATE+ZIP` | `AddressBook.HtmlFormattedAddress` | straight copy |
| `20_POLICY.EFF_DATE` | `Coverage.EffectiveDate` | straight copy |
| `20_POLICY.EXP_DATE` | `Coverage.ExpirationDate` | straight copy |
| `29_30_BUSAUTO_VEHICLE.VIN` | `Vehicle.VIN` | straight copy |
| `29_30_BUSAUTO_VEHICLE.VEH_YEAR` | `Vehicle.VehicleYear` | straight copy |
| `29_30_BUSAUTO_VEHICLE.VEH_MAKE` | `Vehicle.CustomMake` | straight copy |
| `29_30_BUSAUTO_VEHICLE.VEH_MODEL` | `Vehicle.CustomModel` | straight copy |
| `29_30_BUSAUTO_VEHICLE.LIC_PLATE_NUM` | `Vehicle.LicensePlate` | straight copy |
| `29_30_BUSAUTO_VEHICLE.REGISTRATION_STATE` | `Vehicle.State` | straight copy |
| `29_30_BUSAUTO_VEHICLE.VEH_BODY_TYPE` | `Vehicle.VehicleType` | straight copy |
| `70_CLAIM.claim_number` | `Claim.ClaimNumber` | straight copy |
| `70_CLAIM.Loss_Date` | `Claim.LossDate` | straight copy |
| `70_CLAIM.loss_state` | `Claim.JurisdictionID` | straight copy |
| `29_30_BUSAUTO_VEHICLE.CLASS_CODE` | `Claim.ClassCode` | straight copy |
| `70_CLAIM.loss_address_1` | `Claim.InjuryAddress1` | straight copy |
| `70_CLAIM.loss_address_2` | `Claim.InjuryAddress2` | straight copy |
| `70_CLAIM.loss_city` | `Claim.InjuryCity` | straight copy |
| `70_CLAIM.loss_zip` | `Claim.InjuryZipCode` | straight copy |
| `70_CLAIM.loss_state` | `Claim.InjuryState` | straight copy |
| `70_CLAIM.loss_county` | `Claim.InjuryCounty` | straight copy |
| `70_CLAIM.catastrophe` | `Claim.CatastropheID` | straight copy |
| `70_CLAIM.loss_long_desc` | `Claim.ClaimLossDesc` | straight copy |
| `70_CLAIM.incident_date` | `Claim.LossDateSecondary` | straight copy |
| `70_CLAIM.loss_address_1+loss_address_2+loss_city+loss_state+loss_zip` | `Claim.InjuryFormattedAddress` | straight copy |
| `60_CLAIMANT.claimant_type` | `Claimant.ClaimantTypeID` | straight copy |
| `60_CLAIMANT.individual_status` | `Claimant.ClaimantStatusID` | straight copy |
| `29_32_BUSAUTO_DRIVER_VIOLATIONS.DEATH_IND` | `Claimant.DeathResultOfInjury` | straight copy |
| `60_CLAIMANT.drivers_license_state` | `Claimant.DriverLicenseState` | straight copy |
| `60_CLAIMANT.drivers_license_num` | `Claimant.DriverLicense` | straight copy |
| `70_CLAIM.close_date` | `Claimant.ClosedDate` | straight copy |
| `60_CLAIMANT.in_suit_checkbox` | `Claimant.Litigated` | transform [Y] to 1, [N] to 0 |
| `70_CLAIM.type_of_loss` | `Claimant.LossTypeID` | straight copy |
| `60_CLAIMANT.prinicpal_claimant_checkbox or claimant_checkbox` | `Claimant.InsuredIsClaimant` | straight copy |
| `29_31_BUSAUTO_DIRVERS.LIC_SUSPEND_REASON` | `Claimant.SuspensionNarrative` | straight copy |
| `60_CLAIMANT.ssn_or_fein` | `Claimant.EmployeeSSNReleaseOnFile` | if it is not NULL then 1 else 0 |
| `70_CLAIM.close_date` | `ClaimantCoverage.ClosedDate` | straight copy |
| `74_CLAIM_RESERVE.tran_date` | `Reserve.ProcessedDate` | straight copy |
| `74_CLAIM_RESERVE.current_reserve_adj_amount expense_reserve_adj_amount` | `Reserve.ReserveAmount` | straight copy |
| `72_CLAIM_PAYMENT.check_amount` | `Payment.Amount` | straight copy |
| `72_CLAIM_PAYMENT.check_date` | `Payment.CheckDate` | straight copy |
| `72_CLAIM_PAYMENT.check_number` | `Payment.CheckNumber` | straight copy |
| `72_CLAIM_PAYMENT.check_amount` | `Payment.CheckAmount` | straight copy |
| `72_CLAIM_PAYMENT.void_date` | `Payment.VoidDate` | straight copy |
| `72_CLAIM_PAYMENT.check_memo` | `Payment.Comments` | straight copy |

### Appendix B. Method and limits

- **Mapping side.** The mapping workbook as captured in the reviewer wiki (15 target tables, one row per target column). Sample data values are not included. Source columns exist only where a mapping was written, so the OOIDA source model is known only through the source tables named in the workbook.
- **ClaimsXPress side.** Static analysis of the repository: 551 tables, 1,436 stored procedures, 1,090 ASMX web methods, 92 REST actions, 354 screens. Foreign keys are the declared ones plus column names that match a table name, so some relationships are missing and a few may be wrong.
- **Checked by reading the SQL.** The computed columns (`Insured.LastFirstName`, `Insured.InsuredTypeName`), the NOT NULL status of `Contact.DependentBirthOrderID`, `AddressBook.DependencyExtentID` and `InsuredLocation.ZipCode`, the void procedure inserting an offsetting payment row, and the reserve procedures using `SUM(ReserveAmount)`.
- **Not checked.** Nothing was run. No sample claim was loaded or traced end to end in a CXP database. Procedures that build SQL dynamically may write tables that the analysis does not see. The deployed ETL code was not reviewed, only its design and status reports. Any gap here may already be handled in code and just missing from the workbook.
- **Judgment calls.** Severity, the priority of the unconverted table groups, and the dashed lineage links to unused source tables are my reading, flagged where used.

### Appendix C. Glossary

| Term | Meaning |
|---|---|
| CXP | ClaimsXPress, the Insurity claims product that receives the data |
| OOIDA | The client whose claims are being converted |
| ETL | Extract, transform, load |
| SSIS | SQL Server Integration Services, runs the packages |
| raw, stg, wrk, dbo, ctl, recon | The six SQL Server schemas used by the conversion |
| Claimant | In CXP, the person or vehicle a claim feature is opened for |
| Reserve ledger | CXP stores reserve changes as rows and sums them |
| RAID | Risks, assumptions, issues, dependencies log |