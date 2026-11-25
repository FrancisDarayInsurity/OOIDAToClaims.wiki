# ClaimXPress Data Mapping and Transformation Logic

---

## Data Mapping Overview

This document details the transformation logic from OOIDA source system to ClaimXPress (CXP) target system.

---

## Key Mapping Patterns

### 1. Policy Mapping

**Source:** `OOIDA_ETLSTG.[stg].[vw_PolicyDedup]`
**Target:** `OOIDA_ClaimsXpress.[dbo].[Policy]`
**Procedure:** `usp_LoadCXPPolicy`

#### Key Field Mappings

| OOIDA Source | CXP Target | Transformation |
|---|---|---|
| PolNo | PolicyNumber | Direct |
| BrokCode | ProducerCode | Direct |
| CustCode | ExternalKey | Direct (links to Insured) |
| InceptDate | InceptionDate | Direct |
| RenewalOfPolNo | PreviousPolicyNumber | Direct |
| FullTermPrem | Premium | Direct |
| BrokCode (EntityId) → Entity table → EntityID | InsurerID | Join via Entity lookup table |
| CustCode → Insured table | InsuredID | Join lookup to resolved Insured record |
| (hardcoded) | InsuranceLineID | 5 (Commercial Auto) |
| (hardcoded) | PolicyTypeCode | 'AUTO' |
| (hardcoded) | EnteredBy / UpdatedBy | 'OOIDA Conversion' |
| GETDATE() | EntryDate / UpdatedDate | Current timestamp |

#### Deduplication Logic
- **View:** `vw_PolicyDedup` pre-filters duplicate policies
- **Dedup Key:** PolNo (policy number)
- **Logic:** `ROW_NUMBER() OVER (PARTITION BY P.PolNo ORDER BY P.PolNo)`
- **Filter:** Only import row where RowNum = 1

#### Update vs Insert
**UPDATE if:**
- InsurerID changed
- InsuredID changed
- Premium changed
- ProducerCode changed
- ExternalKey changed
- InceptionDate changed
- PreviousPolicyNumber changed

**INSERT if:**
- Policy doesn't exist in target

---

### 2. Vehicle Mapping

**Source:** `OOIDA_ETLSTG.[stg].[BusAutoVehicle]`
**Target:** `OOIDA_ClaimsXpress.[dbo].[Vehicle]`
**Procedure:** `usp_LoadCXPVehiclePolicy`

#### Key Field Mappings

| OOIDA Source | CXP Target | Transformation |
|---|---|---|
| VehicleType | VehicleTypeID | Join lookup to `dbo.VehicleType` |
| Vin | Vin | Direct |
| VehYear | VehicleYear | Direct |
| VehMake | VehicleMakeID | Join lookup to `dbo.VehicleMake` |
| VehModel | VehicleModelID | Join lookup to `dbo.VehicleModel` |
| LicPlateNum | LicensePlate | Direct |
| RegistrationState | State | Direct |
| Odometer | Mileage | Direct |
| PolNo + Lob + SeqNo + 'PL' | ExternalKey | Concatenation: PolNo;Lob;SeqNo;PL |
| IsCurrent = 1 | (filter) | Only current records |

#### External Key Format
```
ExternalKey = PolNo + ';' + Lob + ';' + SeqNo + ';' + 'PL'
Example: 'ABC123456;01;01;PL'
```

#### Deduplication Logic
- **Dedup Key:** VIN, PolNo
- **Logic:** `ROW_NUMBER() OVER (PARTITION BY Vin, PolNo ORDER BY Lob DESC)`
- **Purpose:** Select one vehicle record per VIN-Policy combination
- **Priority:** LOB DESC (line of business priority)

#### Status Field Defaults
- CustomMake / CustomModel: populated if lookup fails
- VehicleYear: required (not null)

---

### 3. Driver Mapping

**Source:** `OOIDA_ETLSTG.[stg].[BusAutoDrivers]`
**Target:** `OOIDA_ClaimsXpress.[dbo].[Driver]`
**Procedure:** `usp_LoadCXPDriver`

#### Key Field Mappings

| OOIDA Source | CXP Target | Transformation |
|---|---|---|
| PolNo + Lob + SeqNo | ExternalKey | Concatenation: PolNo;Lob;SeqNo (address book key) |
| PolNo + Lob + SeqNo | (lookup AddressBook) | Join to `dbo.AddressBook` via ExternalKey |
| AddressBookID | AddressBookID | FK reference |
| IsCurrent = 1 | (filter) | Only current drivers |

#### Driver Record Structure
- **EnteredBy / UpdatedBy:** 'OOIDA Conversion'
- **EntryDate / UpdatedDate:** Current timestamp
- **Included:** Marked with driver inclusion flag
- **Unlisted:** Set to 0 (listed)

#### Integration with AddressBook
Drivers reference AddressBook entries, which contain:
- Full name / name components
- Address (Line 1, Line 2, City, County, State, Zip)
- Phone number
- Fax number

---

### 4. Insured/Policyholder Mapping

**Source:** `OOIDA_ETLSTG.[stg].[Insured]`
**Target:** `OOIDA_ClaimsXpress.[dbo].[Insured]`
**Procedure:** `usp_LoadCXPInsured`

#### Key Field Mappings

| OOIDA Source | CXP Target | Transformation |
|---|---|---|
| CustCode | ExternalKey | Direct (primary lookup key) |
| FullName (from joined Name table) | FullName | Direct or composed |
| FirstName | FirstName | Direct |
| MiddleName | MiddleName | Direct |
| LastName | LastName | Direct |
| CustType | EntityType | 'O' → 'C' (Corporate), 'I' → 'I' (Individual) |
| Fein | TaxID | Direct |
| EmailAddress | Email | Direct |
| PhoneNum | PhoneNumber | Direct (primary) |
| PhoneNum (secondary) | Fax | Direct (secondary phone as fax) |
| Address fields | Address1, Address2, City, County, State, Zip | Direct from joined Address table |

#### Entity Type Translation
```sql
CASE CustType
	WHEN 'O' THEN 'C'  -- Organization = Corporate
	WHEN 'I' THEN 'I'  -- Individual = Individual
	ELSE 'C'            -- Default = Corporate
END
```

#### Slowly Changing Dimension (SCD)
- **Table:** `InsuredSCD` (tracks historical insured changes)
- **Procedure:** `usp_LoadCXPInsuredSCD`
- **Purpose:** Maintain version history of insured attribute changes

#### Location Table
- **Table:** `InsuredLocation` (tracks insured locations)
- **Procedure:** `usp_LoadCXPInsuredLocation`

---

### 5. Claim Mapping

**Source:** `OOIDA_ETLSTG.[stg].[Claim]`
**Target:** `OOIDA_ClaimsXpress.[dbo].[Claim]`
**Procedure:** `usp_LoadCXPClaim`

#### Key Field Mappings

| OOIDA Source | CXP Target | Transformation |
|---|---|---|
| ClaimNumber | ClaimNumber | Direct |
| PolNo | (lookup Policy) | Join to resolved Policy record |
| (resolved Policy) | PolicyID | FK reference |
| (resolved PolicyArticle) | PolicyPeriodID | FK reference |
| LossDate | LossDate | Direct |
| (hardcoded) | LossTime | '12:00 AM' (default) |
| ClassCode (from PolicyArticle) | ClassCode | Direct; default '8389' if missing |
| (hardcoded) | ManualClassCode | (empty) |
| (hardcoded) | ExaminerCode | 'OOIDA Conversion' |
| (lookup Jurisdiction) | JurisdictionID | Join via state/jurisdiction codes |
| (hardcoded) | InsuranceLineID | 5 (Commercial Auto) |
| LossAddress1 | InjuryAddress1 | Direct |
| LossAddress2 | InjuryAddress2 | Direct |
| LossCity | InjuryCity | Direct |
| LossState | InjuryState | Direct |
| LossZip | InjuryZipCode | Direct |
| LossCounty | InjuryCounty | Direct |
| (hardcoded defaults) | BusinessNatureID, InjuryLocationID, etc. | 0 or empty |

#### Claim Article Integration
- **Source:** `stg.PolicyArticle` (joined for ClassCode)
- **Dedup:** `ROW_NUMBER() OVER (PARTITION BY PolNo ORDER BY SeqNo)`
- **Filter:** IsCurrent = 1

#### Injury Address Details
Extracted from OOIDA claim loss information:
- LossAddress1 / LossAddress2
- LossCity / LossZip / LossState / LossCounty

#### Driver Ranking
- **Source:** `stg.BusAutoDrivers`
- **Logic:** `ROW_NUMBER() OVER (PARTITION BY PolNo ORDER BY SeqNo ASC)`
- **Purpose:** Select ranked driver for claim reference

---

### 6. Reserve Mapping

**Source:** `OOIDA_ETLSTG.[stg].[ClaimReserve]`
**Target:** `OOIDA_ClaimsXpress.[dbo].[Reserve]`
**Procedure:** `usp_LoadCXPReserve`

#### Key Field Mappings

| OOIDA Source | CXP Target | Transformation |
|---|---|---|
| (lookup Claimant) | ClaimantID | Join via claim and claimant resolution |
| ExpenseReserveType | ReserveTypeID | CTE lookup: if empty → '5502' else '5501' |
| TranDate | ProcessedDate | Direct |
| CurrentReserveAdjAmount | ReserveAmount | Direct (current amount) |
| (calculated) | (prior amounts) | Computed from reserve history |

#### Reserve Type Lookup Logic
```sql
-- From CTE: ExpenseReserveType
IF ExpenseReserveType = '' OR IS NULL
	THEN ReserveTypeID = '5502'  -- Expense reserve
	ELSE ReserveTypeID = '5501'  -- Specific type
```

#### Deduplication Logic
- **Dedup Key:** ClaimantID, ReserveTypeID, ProcessedDate, ReserveAmount
- **Logic:** `ROW_NUMBER() OVER (PARTITION BY [...] ORDER BY [...] DESC)`
- **Purpose:** Select highest/most recent reserve record

---

### 7. Payment Mapping

**Source:** Staging tables
**Target:** `OOIDA_ClaimsXpress.[dbo].[Payment]`
**Procedure:** `usp_LoadCXPPayment`

#### Key Payment Fields
- **PaymentID** (PK)
- **ClaimantID / ClaimID** (FK references)
- **PaymentType** (payment classification)
- **PaymentAmount** (amount paid)
- **PaymentDate** (when payment was made)
- **Payee** (recipient details)
- **PaymentMethod** (check, direct deposit, etc.)

---

### 8. Generic Transformation Patterns

#### ExternalKey Convention
Used throughout for source-to-target traceability:
```
Format patterns:
- Policy: PolNo
- Vehicle: PolNo;Lob;SeqNo;PL
- Driver/Address: PolNo;Lob;SeqNo
- Claim: ClaimNumber
- Claimant: ClaimNumber;ClaimantSeq
- Reserve: ClaimNumber;ClaimantSeq;ReserveType
```

#### Date Handling
- **LossDate:** From OOIDA, assumed date portion
- **LossTime:** Defaulted to '12:00 AM' (midnight)
- **EntryDate / UpdatedDate:** Set to GETDATE() (current timestamp)
- **ProcessedDate:** From TranDate in source

#### Status/Flag Defaults
| Field | Default | Logic |
|---|---|---|
| Active | 1 | Most records active on load |
| Included | (empty) | Driver inclusion status |
| Unlisted | 0 | Drivers marked as listed |
| EnteredBy | 'OOIDA Conversion' | Migration marker |
| UpdatedBy | 'OOIDA Conversion' | Migration marker |

#### Null Handling
```sql
-- Common NULL handling pattern
ISNULL(SourceField, '')      -- Empty string default
ISNULL(SourceField, 0)       -- Zero default for numeric
ISNULL(SourceField, 1)       -- One default for flags
```

---

### 9. Coverage Mapping

**Source:** Staging coverage tables
**Target:** `OOIDA_ClaimsXpress.[dbo].[Coverage]` and `[dbo].[ClaimantCoverage]`
**Procedures:** `usp_LoadCXPCoverage`, `usp_LoadCXPClaimantCoverage`

#### Coverage Record
- **CoverageID** (PK)
- **CoverageTypeID** (FK to master)
- **CoverageCode / CoverageDesc** (lookup or direct)
- **CoverageLimitAmount** (policy limit)
- **DeductibleAmount** (deductible)

#### Claimant Coverage
- **ClaimantCoverageID** (PK)
- **ClaimantID** (FK)
- **CoverageID** (FK)
- **Status** (covered, denied, etc.)
- **EffectiveDateFrom / EffectiveDateTo**

---

## Transformation Process Flow

### High-Level Sequence

1. **Extract:** SSIS pulls from OOIDA_TruckPolicyClaims
   - BusAutoVehicle, BusAutoDrivers, PolicyArticle, etc.

2. **Load to Staging:** Data lands in OOIDA_ETLSTG
   - `stg.*` tables (staging layer)
   - Apply basic filtering (IsCurrent = 1, etc.)

3. **Transform & Load:** SQL procedures execute in order
   - Master data first (VehicleType, VehicleMake, CoverageType)
   - Party data (Insured, Driver, Contact)
   - Policy data (Policy, PolicyPeriod, Vehicle)
   - Claim data (Claim, Claimant, Coverage)
   - Financial data (Reserve, Payment)

4. **Validation & Logging:**
   - `usp_MigrationLog_Start` - log beginning
   - SQL MERGE operations track INSERT/UPDATE counts
   - `usp_MigrationLog_Error` - log any errors
   - `usp_MigrationLog_End` - log completion

5. **Publish:** Data available in OOIDA_ClaimsXpress
   - Operational database ready for CXP application

---

## Validation and Error Handling

### Key Validations

1. **Referential Integrity:**
   - Policy must resolve before Claim load
   - Insured must resolve before Policy load
   - Vehicle must resolve before VehiclePolicy load

2. **Data Quality:**
   - Required fields checked (ExternalKey not null)
   - Invalid character handling
   - Numeric bounds validation

3. **Deduplication:**
   - Duplicate records filtered (ROW_NUMBER ranking)
   - Same-entity rollups handled

### Transaction Control

Each procedure follows pattern:
```sql
BEGIN TRANSACTION
  ... MERGE operation ...
IF @DebugOnly = 1
  ROLLBACK TRANSACTION  -- Dry run
ELSE
  COMMIT TRANSACTION    -- Persist changes
END
```

**DebugOnly Parameter:**
- `1` = Rollback (test run, no changes)
- `0` = Commit (persist to database)

---

## Entity Models in C#

**Location:** `C:\Code\ClaimsXPress\Systema.Sims\Systema.Sims.BusinessObjects\Claims\`

### Key Business Objects

- `Claim.cs` - Claim entity model
- `Claimant.cs` - Claimant entity model
- `Driver.cs` - Driver entity model
- `Insured.cs` - Insured entity model
- `Policy.cs` - Policy entity model
- `Vehicle.cs` - Vehicle entity model
- `Coverage.cs` - Coverage entity model
- `Reserve.cs` - Reserve entity model
- `Payment.cs` - Payment entity model
- `AddressBook.cs` - Address book entity

### API Data Contracts

**Location:** `C:\Code\ClaimsXPress\Systema.Sims\API.DataContract\`

- `Common/Insured.cs` - API Insured contract
- `Claim/InsuredDriver.cs` - Insured driver details
- `Claim/InsuredVehicle.cs` - Insured vehicle details
- `Claim/AdditionalInsured.cs` - Additional insured parties
- `Policy/*/InsuredReference.cs` - Policy insured references

### API Mappers

**Location:** `C:\Code\ClaimsXPress\Systema.Sims\API.Service\Claim\Mappers\`

- `AdditionalInsuredMapper.cs` - Maps additional insured entities
- `DriverMapper.cs` - Maps driver data to API contracts

---

## Summary

The CXP data transformation:
1. **Extracts** from OOIDA source system via SSIS
2. **Stages** in OOIDA_ETLSTG with data quality filtering
3. **Transforms** using lookup joins and business logic
4. **Loads** via SQL MERGE operations (upsert pattern)
5. **Tracks** with ExternalKey and migration logging
6. **Validates** with referential integrity and deduplication
7. **Publishes** clean data to OOIDA_ClaimsXpress target

The design supports both initial bulk migration and ongoing incremental loads through the OOIDA Claims Data SSIS package.

