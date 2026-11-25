# ClaimXPress (CXP) Master Data & OOIDA Integration Documentation

## Overview
This document provides comprehensive documentation for the ClaimXPress (CXP) data model, including master data tables, transaction tables, and the OOIDA (Owner-Operator Independent Drivers Association) import pipeline. It serves as a reference for understanding data structures, transformation mappings, and integration workflows.

---

## 1. MASTER DATA TABLES

Master data tables serve as reference tables that define the core business entities and dimensions used throughout the CXP system.

### Policy Table
Stores policy information and serves as the central policy record.

**Key Columns:**
- **PolicyNumber**: Unique identifier for the policy (from OOIDA: stg.Policy.PolNo)
- **InsurerID**: Foreign key to Insurer table
- **InsuredID**: Foreign key to Insured table (policyholder)
- **InsuranceLineID**: Type of insurance line (e.g., 5=AUTO)
- **PolicyTypeCode**: Code indicating policy type (e.g., 'AUTO')
- **Premium**: Full term premium amount (from OOIDA: stg.Policy.FullTermPrem)
- **ProducerCode**: Broker/producer code
- **ExternalKey**: External system identifier
- **InceptionDate**: Policy effective start date (from OOIDA: stg.Policy.InceptDate)
- **PreviousPolicyNumber**: Link to prior policy if renewal (from OOIDA: stg.Policy.RenewalOfPolNo)

### Insured Table
Represents the policyholder (individual or organization).

**Key Columns:**
- **InsuredID**: Primary key
- **InsuredName1**: Primary name (from OOIDA: Consumer.FirstName + MiddleName + LastName for Individual, or CustName for Organization)
- **Address**: Street address (from OOIDA: stg.Address - default address)
- **City**: City name (from OOIDA: stg.Address)
- **State**: State code (from OOIDA: stg.Address)
- **ZipCode**: Postal code (from OOIDA: stg.Address)
- **TaxID**: Tax identification number / FEIN (from OOIDA: stg.Consumer.Fein)
- **PhoneNumber**: Primary phone (from OOIDA: stg.Phone - default phone)
- **ContactName**: Primary contact person name
- **Email**: Email address (from OOIDA: stg.Consumer.EmailAddress)
- **InsuredTypeCode**: Type of insured ('I'=Individual, 'C'=Corporate/Organization from OOIDA: stg.Consumer.CustType)
- **DBA**: Doing Business As name (from OOIDA: stg.Consumer.Dba)
- **ExternalKey**: External system key (from OOIDA: stg.Consumer.CustCode)

### Insurer Table
Represents the insurance company providing the coverage.

**Key Columns:**
- **InsurerID**: Primary key
- **InsurerCode**: Unique code for insurer (from OOIDA: stg.Policy.BrokCode lookup to Entity)
- **InsurerName**: Full name of insurer
- **Address**: Headquarters address
- **City**: City
- **State**: State
- **ZipCode**: Postal code
- **ContactName**: Primary contact
- **PhoneNumber**: Contact phone
- **Email**: Contact email

### Vehicle Table
Represents physical vehicles covered under policies.

**Key Columns:**
- **VehicleID**: Primary key
- **VIN**: Vehicle Identification Number (from OOIDA: stg.BusAutoVehicle.Vin)
- **VehicleYear**: Year of manufacture (from OOIDA: stg.BusAutoVehicle.VehYear)
- **VehicleTypeID**: Foreign key to VehicleType
- **MakeID**: Foreign key to VehicleMake (from OOIDA: stg.BusAutoVehicle.VehMake lookup)
- **ModelID**: Foreign key to VehicleModel (from OOIDA: stg.BusAutoVehicle.VehModel lookup)
- **LicensePlate**: License plate number (from OOIDA: stg.BusAutoVehicle.LicPlateNum)
- **State**: Registration state (from OOIDA: stg.BusAutoVehicle.RegistrationState)
- **Mileage**: Current mileage/odometer reading (from OOIDA: stg.BusAutoVehicle.Odometer)
- **ExternalKey**: External identifier (composition: PolNo + ';' + Lob + ';' + SeqNo + ';PL')

### VehicleType Table
Master data for vehicle type classifications.

**Key Columns:**
- **VehicleTypeID**: Primary key
- **VehicleTypeCode**: Type code (from OOIDA: stg.BusAutoVehicle.VehicleType)
- **VehicleTypeDesc**: Description (e.g., 'Truck', 'Car', 'Tractor', 'Trailer')

### VehicleMake Table
Master data for vehicle manufacturers/makes.

**Key Columns:**
- **MakeID**: Primary key
- **VehicleMakeCode**: Make code
- **VehicleMakeDesc**: Description (from OOIDA: stg.BusAutoVehicle.VehMake)

### VehicleModel Table
Master data for vehicle models.

**Key Columns:**
- **ModelID**: Primary key
- **MakeID**: Foreign key to VehicleMake
- **VehicleModelCode**: Model code
- **VehicleModelDesc**: Description (from OOIDA: stg.BusAutoVehicle.VehModel)

### Driver Table
Represents drivers associated with policies.

**Key Columns:**
- **DriverID**: Primary key
- **AddressBookID**: Foreign key to AddressBook (links driver to party information)
- **DriverLicenseNumber**: License number
- **DriverLicenseState**: State of license
- **DriverLicenseExpDate**: License expiration date
- **DateOfBirth**: Driver birth date
- **FirstName**: First name
- **LastName**: Last name
- **ExternalKey**: External identifier (composition: PolNo + ';' + Lob + ';' + SeqNo)

### AddressBook Table
Central entity reference table linking parties (insureds, drivers, providers, etc.).

**Key Columns:**
- **AddressBookID**: Primary key
- **EntityTypeCode**: Type of entity ('Insured', 'Driver', 'Vendor', 'Broker', etc.)
- **ExternalKey**: External system identifier
- **Name**: Entity name
- **IsActive**: Active status indicator

### Contact Table
Stores contact information for various entities.

**Key Columns:**
- **ContactID**: Primary key
- **AddressBookID**: Foreign key to AddressBook
- **ContactType**: Type (e.g., 'Phone', 'Email', 'Fax', 'Address')
- **Value**: Contact detail value
- **IsPrimary**: Whether this is the primary contact of this type

### CoverageType Table
Master data for types of insurance coverage.

**Key Columns:**
- **CoverageTypeID**: Primary key
- **CoverageTypeCode**: Code (from OOIDA: stg.PolicyArticle or policy article data)
- **CoverageTypeDesc**: Description (e.g., 'Liability', 'Collision', 'Comprehensive')

### Coverage Table
Specific coverage details applied to policies and claims.

**Key Columns:**
- **CoverageID**: Primary key
- **PolicyPeriodID**: Foreign key to PolicyPeriod
- **CoverageTypeID**: Foreign key to CoverageType
- **CoverageLimitAmount**: Policy limit for this coverage
- **DeductibleAmount**: Deductible for this coverage
- **EffectiveDate**: Coverage effective date
- **ExpirationDate**: Coverage expiration date

### PolicyPeriod Table
Represents the effective periods of policies.

**Key Columns:**
- **PolicyPeriodID**: Primary key
- **PolicyID**: Foreign key to Policy
- **PeriodStartDate**: Period start date
- **PeriodEndDate**: Period end date
- **IsCurrent**: Whether this is the current active period

### PolicyPeriodUnit Table
Tracks units (vehicles, locations, etc.) covered under a policy period.

**Key Columns:**
- **PolicyPeriodUnitID**: Primary key
- **PolicyPeriodID**: Foreign key to PolicyPeriod
- **UnitType**: Type of unit (e.g., 'Vehicle')
- **UnitExternalKey**: External identifier for the unit

---

## 2. TRANSACTION TABLES

Transaction tables record claim-related events and financial transactions.

### Claim Table
Claim header record containing claim summary information.

**Key Columns:**
- **ClaimID**: Primary key
- **ClaimNumber**: Unique claim identifier (from OOIDA: stg.Claim.ClaimNumber)
- **PolicyID**: Foreign key to Policy
- **PolicyPeriodID**: Foreign key to PolicyPeriod
- **LossDate**: Date of loss event (from OOIDA: stg.Claim.LossDate)
- **LossTime**: Time of loss (from OOIDA: stg.Claim - hardcoded to '12:00 AM' if not provided)
- **JurisdictionID**: Foreign key to Jurisdiction (from OOIDA: stg.Claim.JurisdictionCode lookup)
- **ClassCode**: Classification code (from OOIDA: stg.PolicyArticle.ClassCode, defaults to '8389')
- **InsuranceLineID**: Line of insurance (Hardcoded: 5=AUTO)
- **ClaimStatus**: Status indicator
- **OpenCloseDate**: Date claim was closed
- **ClaimReceiptDate**: Date claim was received

### Claimant Table
Individual or entity with a claim under a policy.

**Key Columns:**
- **ClaimantID**: Primary key
- **ClaimID**: Foreign key to Claim
- **ClaimantName**: Name of claimant (from OOIDA: stg.Claimant)
- **ClaimantStatus**: Status code (from OOIDA: stg.Claimant)
- **TotalGrossIncurred**: Aggregate of all payments and reserves (from OOIDA: Aggregated sum of CheckAmount + Reserves)
- **AddressBookID**: Foreign key to AddressBook (may reference driver or vendor)

### ClaimantCoverage Table
Maps claimants to the coverage types under which claims are filed.

**Key Columns:**
- **ClaimantCoverageID**: Primary key
- **ClaimantID**: Foreign key to Claimant
- **CoverageID**: Foreign key to Coverage
- **CoverageAmount**: Amount of coverage applied
- **IsActive**: Active status

### Payment Table
Records financial payments made for claims.

**Key Columns:**
- **PaymentID**: Primary key
- **ClaimantID**: Foreign key to Claimant
- **PaymentType**: Type of payment (from OOIDA: 'EXPENSE OTHER' or 'INDEMNITY OTHER')
- **Amount**: Payment amount (from OOIDA: stg.ClaimPayment.CheckAmount)
- **CheckDate**: Date check issued (from OOIDA: stg.ClaimPayment.CheckDate)
- **CheckNumber**: Check number (from OOIDA: stg.ClaimPayment.CheckNumber)
- **PayeeTypeCode**: Type of payee ('C'=Corporate, 'I'=Individual, from OOIDA: Provider determination)
- **PayeeID**: Foreign key to AddressBook/Entity for payee
- **FromDate**: Service period start (from OOIDA: stg.ClaimPayment.BillDate)
- **ThroughDate**: Service period end (from OOIDA: stg.ClaimPayment.BillDate)
- **DueDate**: Payment due date (from OOIDA: stg.ClaimPayment.BillDate)
- **PaymentMethodID**: Method of payment (Hardcoded: 10)
- **Approved**: Approval flag (Hardcoded: 1=Yes)
- **ReserveTypeID**: Foreign key to ReserveType (Hardcoded: EXPENSE reserve)

### Reserve Table
Records reserved amounts set aside for claims.

**Key Columns:**
- **ReserveID**: Primary key
- **ClaimantID**: Foreign key to Claimant
- **ReserveTypeID**: Foreign key to ReserveType
- **ReserveAmount**: Amount of reserve (from OOIDA: stg.ClaimReserve.CurrentReserveAdjAmount + ExpenseReserveAdjAmount)
- **ProcessedDate**: Date reserve was recorded (from OOIDA: stg.ClaimReserve.TranDate)
- **IsCurrent**: Whether this is the current active reserve
- **Notes**: Reserve notes/description

### VehicleClaim Table
Links vehicles to claims.

**Key Columns:**
- **VehicleClaimID**: Primary key
- **VehicleID**: Foreign key to Vehicle
- **ClaimID**: Foreign key to Claim
- **Role**: Vehicle role in claim ('Claimant Vehicle', 'At Fault Vehicle', etc.)

### VehiclePolicy Table
Links vehicles to policies for coverage tracking.

**Key Columns:**
- **VehiclePolicyID**: Primary key
- **VehicleID**: Foreign key to Vehicle
- **PolicyID**: Foreign key to Policy
- **SequenceNumber**: Order of vehicles on policy
- **EffectiveDate**: Coverage effective date
- **ExpirationDate**: Coverage expiration date

### VehicleDriverPolicy Table
Associates drivers with vehicles under a specific policy.

**Key Columns:**
- **VehicleDriverPolicyID**: Primary key
- **VehicleID**: Foreign key to Vehicle
- **DriverID**: Foreign key to Driver
- **PolicyID**: Foreign key to Policy
- **DriverRank**: Driver ranking/priority (uses first ranked driver)
- **IsIncluded**: Whether driver is included on policy (1=Yes, 0=No)
- **EffectiveDate**: Assignment effective date
- **ExpirationDate**: Assignment expiration date

---

## 3. OOIDA IMPORT PIPELINE

The OOIDA integration pipeline transforms raw insurance data from the Owner-Operator Independent Drivers Association into the standardized ClaimXPress data model through a multi-stage ETL process.

### A. OOIDA Data Source Tables (in stg schema)

Staging tables that receive OOIDA raw data, implementing SCD Type 2 (Slowly Changing Dimension) tracking:

**stg.Policy**
- Source policy data from OOIDA export
- Key columns: PolNo, BrokCode, CustCode, FullTermPrem, BrokCode, InceptDate, RenewalOfPolNo
- SCD columns: EffectiveStartDate, EffectiveEndDate, IsCurrent, BatchId

**stg.Claimant**
- Source claimant data from OOIDA export
- Claimant party information linked to claims
- SCD tracking for historical changes

**stg.Claim**
- Source claim data from OOIDA export
- Key columns: ClaimNumber, LossDate, JurisdictionCode
- SCD tracking for claim updates

**stg.ClaimPayment**
- Source payment/check data from OOIDA export
- Key columns: CheckAmount, CheckDate, CheckNumber, BillDate, Expense flag, ProviderCode
- Transactions tied to claimants

**stg.ClaimReserve**
- Source reserve data from OOIDA export
- Key columns: TranDate, CurrentReserveAdjAmount, ExpenseReserveAdjAmount, ExpenseReserveType
- SCD tracking for reserve adjustments

**stg.Consumer**
- Source consumer/insured data from OOIDA export
- Key columns: CustCode, FirstName, MiddleName, LastName, CustName, CustType, Fein, EmailAddress, Dba
- Individual or organization records

**stg.Address**
- Source address data from OOIDA export
- Addresses for consumers, drivers, vendors
- Linked via party key with "default" flag

**stg.Phone**
- Source phone data from OOIDA export
- Phone numbers for parties (Voice, Fax, etc.)
- Linked via party key with "default" flag for primary phone

**stg.Entity**
- Source entity/broker data from OOIDA export
- Brokers, insurers, vendors, entities referenced in policies
- Used for BrokCode → Insurer mapping

**stg.BusAutoVehicle**
- Source vehicle data from OOIDA export
- Key columns: Vin, VehYear, VehMake, VehModel, VehicleType, LicPlateNum, RegistrationState, Odometer
- Vehicles covered under business auto policies

**stg.BusAutoDrivers**
- Source driver data from OOIDA export
- Key columns: Driver identification, licensing info
- Linked to policies with sequence numbers

**stg.PolicyArticle**
- Source policy article/classification data from OOIDA export
- Key columns: ClassCode
- Used for claim classification

**stg.vw_PolicyDedup**
- Deduplicated policy view
- Deduplication logic applied to handle duplicate policy records
- Used as source for policy loading


### B. OOIDA to CXP Mapping (from usp_LoadCXP* procedures)

#### Policy Mapping

Transforms OOIDA policy records into CXP Policy table structure.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| PolicyNumber | stg.Policy.PolNo | Direct mapping |
| Premium | stg.Policy.FullTermPrem | Direct mapping |
| InsurerCode | stg.Policy.BrokCode | Entity table lookup |
| ExternalKey | stg.Policy.CustCode | Direct mapping from customer code |
| InceptionDate | stg.Policy.InceptDate | Direct mapping |
| PreviousPolicyNumber | stg.Policy.RenewalOfPolNo | Direct mapping, links renewal chains |
| InsuranceLineID | Hardcoded | 5 (AUTO) |
| PolicyTypeCode | Hardcoded | 'AUTO' |

#### Insured Mapping

Transforms OOIDA consumer records into CXP Insured table structure.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| ExternalKey | stg.Consumer.CustCode | Direct mapping |
| InsuredName1 | stg.Consumer | Individual: FirstName + MiddleName + LastName; Organization: CustName |
| InsuredTypeCode | stg.Consumer.CustType | 'I'=Individual → 'I'; 'O'=Organization → 'C' |
| Address | stg.Address | Default address record |
| City, State, ZipCode | stg.Address | Default address record components |
| TaxID | stg.Consumer.Fein | Direct mapping |
| PhoneNumber | stg.Phone | Default phone record |
| Fax | stg.Phone | Phone record where type='Fax' |
| Email | stg.Consumer.EmailAddress | Direct mapping |
| DBA | stg.Consumer.Dba | Direct mapping |

#### Claim Mapping

Transforms OOIDA claim records into CXP Claim table structure.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| ClaimNumber | stg.Claim.ClaimNumber | Direct mapping |
| LossDate | stg.Claim.LossDate | Direct mapping |
| LossTime | stg.Claim | Hardcoded to '12:00 AM' if not provided |
| ClassCode | stg.PolicyArticle.ClassCode | Direct mapping; defaults to '8389' if blank |
| JurisdictionID | stg.Claim.JurisdictionCode | Jurisdiction table lookup |
| InsuranceLineID | Hardcoded | 5 (AUTO) |

#### Claimant Mapping

Transforms OOIDA claimant records into CXP Claimant table structure with aggregated amounts.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| ClaimantID | stg.Claimant | Sequential generation |
| ClaimantName | stg.Claimant | Direct mapping |
| ClaimantStatus | stg.Claimant | Direct mapping |
| TotalGrossIncurred | stg.ClaimPayment + stg.ClaimReserve | Aggregated sum: SUM(CheckAmount) + SUM(Reserves) |
| DriverID | stg.BusAutoDrivers | First ranked driver from policy drivers |

#### Vehicle Mapping

Transforms OOIDA vehicle records into CXP Vehicle table structure.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| VIN | stg.BusAutoVehicle.Vin | Direct mapping |
| VehicleYear | stg.BusAutoVehicle.VehYear | Direct mapping |
| MakeID | stg.BusAutoVehicle.VehMake | VehicleMake table lookup |
| ModelID | stg.BusAutoVehicle.VehModel | VehicleModel table lookup |
| VehicleTypeID | stg.BusAutoVehicle.VehicleType | VehicleType table lookup |
| LicensePlate | stg.BusAutoVehicle.LicPlateNum | Direct mapping |
| State | stg.BusAutoVehicle.RegistrationState | Direct mapping |
| Mileage | stg.BusAutoVehicle.Odometer | Direct mapping |
| ExternalKey | stg.BusAutoVehicle | Composition: PolNo + ';' + Lob + ';' + SeqNo + ';PL' |

#### Driver Mapping

Transforms OOIDA driver records into CXP Driver table structure via AddressBook.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| ExternalKey | stg.BusAutoDrivers | Composition: PolNo + ';' + Lob + ';' + SeqNo |
| AddressBookID | stg.BusAutoDrivers | Link to AddressBook via ExternalKey |
| IsIncluded | stg.BusAutoDrivers | 1 if present in policy, 0 if Unlisted |
| DriverRank | stg.BusAutoDrivers | Sequence ranking on policy |

#### Payment Mapping

Transforms OOIDA check/payment records into CXP Payment table structure.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| Amount | stg.ClaimPayment.CheckAmount | Direct mapping |
| CheckDate | stg.ClaimPayment.CheckDate | Direct mapping |
| CheckNumber | stg.ClaimPayment.CheckNumber | Direct mapping |
| FromDate | stg.ClaimPayment.BillDate | Direct mapping |
| ThroughDate | stg.ClaimPayment.BillDate | Direct mapping |
| DueDate | stg.ClaimPayment.BillDate | Direct mapping |
| PaymentType | stg.ClaimPayment.Expense flag | Expense=1 → 'EXPENSE OTHER'; Expense=0 → 'INDEMNITY OTHER' |
| PayeeTypeCode | stg.ClaimPayment.ProviderCode | If present: 'C' (Corporate); Otherwise: derived from entity |
| PayeeID | stg.ClaimPayment.ProviderCode | EntityID from Provider lookup; NULL/0 if not found |
| PaymentMethodID | Hardcoded | 10 |
| Approved | Hardcoded | 1 (Yes) |
| ReserveTypeID | Hardcoded | EXPENSE reserve type |

#### Reserve Mapping

Transforms OOIDA reserve records into CXP Reserve table structure.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| ProcessedDate | stg.ClaimReserve.TranDate | Direct mapping |
| ReserveAmount | stg.ClaimReserve | CurrentReserveAdjAmount + ExpenseReserveAdjAmount |
| ReserveTypeID | stg.ClaimReserve.ExpenseReserveType | 5502=Default Type; 5501=Specific Type |
| Deduplication | Multiple columns | Deduped by: ClaimantID, ReserveTypeID, ProcessedDate, ReserveAmount |

#### PolicyPeriod Mapping

Policy period dates extracted from policy data to structure coverage effective dates.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| PolicyID | stg.Policy | Foreign key link |
| PeriodStartDate | stg.Policy.InceptDate | Direct mapping |
| PeriodEndDate | stg.Policy | Calculated or lookup from policy term |

#### Coverage/Coverages Mapping

Coverage information linked through PolicyPeriod and Claimant records.

| CXP Column | OOIDA Source | Transformation |
|---|---|---|
| PolicyPeriodID | Derived | Link to policy period |
| CoverageTypeID | stg.PolicyArticle | Coverage type classification |
| CoverageLimitAmount | stg.PolicyArticle / Coverage | Policy limits by type |
| DeductibleAmount | Derived | Calculated or policy terms |

---

### C. OOIDA ETL Pipeline Architecture

The OOIDA ETL pipeline implements a three-stage data transformation process:

#### Stage 1: Raw Data Import (SQL SSIS)

**Source:** OOIDA_ETLRAW database (raw.* tables)  
**Tool:** SQL SSIS Package  
**Package Name:** Load OOIDA Claims Data.ispac  
**Process:** Loads raw data from OOIDA export files

**Tables in OOIDA_ETLRAW.raw.*:**
- raw.Policy
- raw.Claimant
- raw.Claim
- raw.ClaimPayment
- raw.ClaimReserve
- raw.Consumer
- raw.Address
- raw.Phone
- raw.Entity
- raw.BusAutoVehicle
- raw.BusAutoDrivers
- raw.PolicyArticle

**Output:** Raw tables populated with OOIDA data as-is from export files

#### Stage 2: Staging/Transformation (usp_LoadMaster)

**Source:** OOIDA_ETLRAW.raw.* (raw tables)  
**Target:** OOIDA_ETLSTG.stg.* (staging tables)  
**Process:** usp_LoadMaster applies SCD Type 2 (Slowly Changing Dimension) tracking

**SCD Type 2 Columns Added:**
- EffectiveStartDate: Date record became effective
- EffectiveEndDate: Date record expired/was superseded
- IsCurrent: Flag indicating current active record (1=Current, 0=Historical)
- BatchId: Batch identifier for load tracking
- InsertedBy: User/process that inserted record
- UpdatedBy: User/process that last updated record
- InsertedDate: Timestamp of insert
- UpdatedDate: Timestamp of update

**Transformations:**
- Deduplication of source data
- Change detection to identify only records that differ from previous load
- Historical tracking of all changes

**Output:** stg.* tables with SCD Type 2 implementation

#### Stage 3: CXP Load (usp_LoadCXP* procedures)

**Source:** OOIDA_ETLSTG.stg.* (staging tables)  
**Target:** OOIDA_ClaimsXpress.dbo.* (production database)  
**Process:** 25+ specialized MERGE operations for each entity type

**Procedures:** usp_LoadCXP* (one per major entity)

**Operations:**
- MERGE (INSERT/UPDATE/DELETE) based on ExternalKey and business logic
- Referential integrity enforcement via foreign keys
- Business rule validation and filtering

**Output:** Production database populated with transformed, deduplicated, and validated data

---

### D. Data Flow Diagram

`
╔═══════════════════════════════════╗
║   OOIDA Export Files              ║
║  (CSV, XML, Database Exports)     ║
╚═══════════════════════════════════╝
        │
        ▼
╔═══════════════════════════════════╗
║ [SSIS: Load OOIDA Claims Raw Data]║
║  "Load OOIDA Claims Data.ispac"   ║
╚═══════════════════════════════════╝
        │
        ▼
╔═══════════════════════════════════╗
║ OOIDA_ETLRAW.raw.*                ║
║ (Raw Import Tables)               ║
║  - raw.Policy                     ║
║  - raw.Claim                      ║
║  - raw.ClaimPayment               ║
║  - raw.Consumer                   ║
║  - raw.Address                    ║
║  - raw.BusAutoVehicle             ║
║  - etc.                           ║
╚═══════════════════════════════════╝
        │
        ▼
╔═══════════════════════════════════╗
║ [usp_LoadMaster]                  ║
║  - Deduplication                  ║
║  - SCD Type 2 Tracking            ║
║  - Change Detection               ║
╚═══════════════════════════════════╝
        │
        ▼
╔═══════════════════════════════════╗
║ OOIDA_ETLSTG.stg.*                ║
║ (Staging Tables with SCD Type 2)  ║
║  - stg.Policy                     ║
║  - stg.Claim                      ║
║  - stg.ClaimPayment               ║
║  - stg.Consumer                   ║
║  - stg.Address                    ║
║  - stg.BusAutoVehicle             ║
║  - etc.                           ║
╚═══════════════════════════════════╝
        │
        ▼
╔═══════════════════════════════════╗
║ [usp_LoadCXP* Procedures] (25+)   ║
║  - usp_LoadCXPVehicleType         ║
║  - usp_LoadCXPVehicleMake         ║
║  - usp_LoadCXPVehicleModel        ║
║  - usp_LoadCXPCoverageType        ║
║  - usp_LoadCXPInsurer             ║
║  - usp_LoadCXPInsured             ║
║  - usp_LoadCXPPolicy              ║
║  - usp_LoadCXPClaim               ║
║  - usp_LoadCXPClaimant            ║
║  - usp_LoadCXPPayment             ║
║  - usp_LoadCXPReserve             ║
║  - etc.                           ║
║  Operations:                      ║
║   - MERGE (INSERT/UPDATE/DELETE)  ║
║   - Business Rule Validation      ║
║   - Referential Integrity         ║
╚═══════════════════════════════════╝
        │
        ▼
╔═══════════════════════════════════╗
║ OOIDA_ClaimsXpress.dbo.*          ║
║ (Production Database)             ║
║ Master Data Tables:               ║
║  - Policy, Insured, Insurer       ║
║  - Vehicle, VehicleType/Make/etc  ║
║  - Driver, Coverage               ║
║ Transaction Tables:               ║
║  - Claim, Claimant                ║
║  - Payment, Reserve               ║
║  - VehicleClaim, etc.             ║
╚═══════════════════════════════════╝
`

---

### E. Load Procedures and Sequence

The following 23 procedures must be executed in dependency order to properly load data with referential integrity:

| Order | Procedure Name | Purpose | Dependencies |
|---|---|---|---|
| 1 | usp_LoadCXPVehicleType | Load vehicle type master data | None (reference table) |
| 2 | usp_LoadCXPVehicleMake | Load vehicle make master data | None (reference table) |
| 3 | usp_LoadCXPVehicleModel | Load vehicle model master data | VehicleMake |
| 4 | usp_LoadCXPCoverageType | Load coverage type master data | None (reference table) |
| 5 | usp_LoadCXPJurisdiction | Load jurisdiction master data | None (reference table) |
| 6 | usp_LoadCXPInsurer | Load insurer master data | None (reference table) |
| 7 | usp_LoadCXPInsured | Load insured/policyholder data | Insurer |
| 8 | usp_LoadCXPAddressBook | Load entity reference data | None (core reference) |
| 9 | usp_LoadCXPPolicy | Load policy header records | Insured, Insurer |
| 10 | usp_LoadCXPPolicyPeriod | Load policy period dimensions | Policy |
| 11 | usp_LoadCXPPolicyPeriodUnit | Load policy period units | PolicyPeriod |
| 12 | usp_LoadCXPVehiclePolicy | Load vehicle-policy joins | Vehicle, Policy |
| 13 | usp_LoadCXPDriverAddressBook | Load driver-AddressBook joins | Driver, AddressBook |
| 14 | usp_LoadCXPDriver | Load driver records | AddressBook |
| 15 | usp_LoadCXPVehicleDriverPolicy | Load driver-vehicle-policy joins | Vehicle, Driver, Policy |
| 16 | usp_LoadCXPVehicle | Load vehicle master data | VehicleType, VehicleMake, VehicleModel |
| 17 | usp_LoadCXPVehicleClaim | Load vehicle-claim joins | Vehicle, Claim |
| 18 | usp_LoadCXPCoverage | Load policy coverage details | PolicyPeriod, CoverageType |
| 19 | usp_LoadCXPClaim | Load claim header records | Policy, PolicyPeriod |
| 20 | usp_LoadCXPClaimant | Load claimant records with aggregations | Claim, Coverage |
| 21 | usp_LoadCXPClaimantCoverage | Load claimant-coverage joins | Claimant, Coverage |
| 22 | usp_LoadCXPContact | Load contact information | AddressBook |
| 23 | usp_LoadCXPPayment | Load payment transactions | Claimant |
| 24 | usp_LoadCXPReserve | Load reserve transactions | Claimant |

**Key Ordering Principles:**

1. **Master Data First:** Reference tables (VehicleType, Make, Model, CoverageType, Jurisdiction, Insurer) must load before dependent tables
2. **Core Entities:** Insured, AddressBook, and Policy tables must load before most transaction tables
3. **Dimension Tables:** PolicyPeriod and Coverage must exist before Claims can be loaded
4. **Drivers:** Driver data depends on AddressBook existence and Policy data
5. **Transactions Last:** Claims, Claimants, Payments, and Reserves load last as they depend on all dimensional data

**Execution Context:**

- All procedures execute within OOIDA_ClaimsXpress database
- Source data accessed from OOIDA_ETLSTG.stg.* tables (staging database)
- MERGE operations handle inserts, updates, and deletes
- Each procedure includes error handling and row count logging


---

## 4. MISSING MAPPINGS / GAPS

Based on analysis of the OOIDA import procedures, the following areas have incomplete mappings, missing data, or potential data quality issues.

### A. Data Not Explicitly Addressed

#### Loss Time Precision
**Issue:** LossTime is hardcoded to '12:00 AM' for all claims  
**Impact:** Actual loss time from OOIDA source is not captured; all claims record as noon  
**Risk:** Loss time precision needed for certain claim types (e.g., multi-vehicle incidents with timing dependencies)  
**Recommendation:** Map OOIDA.stg.Claim.LossTime (if available) to CXP.Claim.LossTime instead of hardcoding

#### Provider/Payee Mapping  
**Issue:** PaymentProvider/ProviderCode from payments appears referenced but EntityID is frequently set to 0 or NULL  
**Impact:** Payee information incomplete; cannot fully track vendor/provider relationships  
**Risk:** Loss of audit trail for vendor payments; potential duplicate vendor records  
**Recommendation:** Implement Provider master data lookup and validate provider code existence before payment record creation

#### Loss Location Details
**Issue:** County/jurisdiction-level location details have limited explicit mapping  
**Current State:** Only JurisdictionCode mapped via lookup; no street address or facility-level location  
**Impact:** Cannot determine loss location at granular level  
**Recommendation:** Map OOIDA.stg.Claim.LossLocation (if available) or link to vehicle's registered address

#### Policy Deductibles
**Issue:** Specific deductible amounts and types not found in explicit mapping procedures  
**Current State:** Coverage table has DeductibleAmount column but usp_LoadCXPCoverage doesn't populate from OOIDA  
**Impact:** Claim analysis cannot adjust for policy deductibles; loss data incomplete  
**Recommendation:** Add deductible mapping from stg.PolicyArticle or policy coverage source data

#### Limitations/Exclusions
**Issue:** Policy limitations, exclusions, and special terms not explicitly mapped  
**Current State:** No data flow for endorsements, amendments, or policy limitations  
**Impact:** Cannot track coverage modifications or exclusions affecting claim eligibility  
**Recommendation:** Define source for limitation data in OOIDA and create mapping procedures

#### Medical Provider Details
**Issue:** For workers' compensation scenarios (if applicable), provider data is limited  
**Current State:** Only generic provider code mapping exists  
**Impact:** Cannot link claims to specific medical providers or track provider performance  
**Recommendation:** Assess if workers' comp data exists in OOIDA; expand provider master data if needed

#### Document/Attachment Metadata
**Issue:** File/document mapping from OOIDA not addressed in current procedures  
**Current State:** No usp_LoadCXPDocument* procedure; attachment metadata not tracked  
**Impact:** Claims lack supporting documentation references; file management disconnected from claim data  
**Recommendation:** Create staging table for document metadata and define document loading procedures

---

### B. Potential Issues

#### Classification Code Defaults
**Issue:** ClassCode defaults to '8389' if missing from stg.PolicyArticle  
**Current State:** Line 10 of Policy → Article → ClassCode mapping uses ISNULL(ClassCode, '8389')  
**Risk:** Claims with missing classification all receive same default code  
**Impact:** Incorrect statistical reporting; loss trends skewed by default code  
**Recommendation:** 
- Audit OOIDA data for NULL ClassCode prevalence
- Implement industry-standard classification fallback if '8389' insufficient
- Flag claims with default classification for manual review

#### Coverage Mapping Derivation
**Issue:** Coverage types are categorized during load but specific per-claimant coverage determined post-claim  
**Current State:** ClaimantCoverage populated after Claimant load; linkage may be incomplete  
**Impact:** Claims may not properly allocate to coverage type; reserve/payment allocation imprecise  
**Recommendation:** Pre-calculate coverage associations during policy load; validate during claimant load

#### Reserve Type Logic
**Issue:** Expense vs Indemnity classification based on ExpenseReserveType field which may be inconsistent  
**Current State:** ReserveTypeID = 5502 (default) or 5501 (specific) based on stg.ClaimReserve.ExpenseReserveType  
**Risk:** Reserve classification incorrect if source field missing or malformed  
**Impact:** Financial reporting separates expenses and losses incorrectly  
**Recommendation:** Validate ExpenseReserveType values; implement business logic for reserve classification when source data ambiguous

#### Deduplication Strategy
**Issue:** Multiple deduplication layers (PolicyDedup view, row numbering) may mask actual changes  
**Current State:** 
- stg.vw_PolicyDedup applied to policies
- Multiple procedures use ROW_NUMBER() with ORDER BY BusinessKey for dedup
- Aggressive deduplication at multiple layers
**Risk:** Legitimate policy amendments/renewals may be excluded; change history lost  
**Impact:** Cannot track policy modifications; SCD Type 2 historical tracking ineffective  
**Recommendation:** 
- Document deduplication logic clearly
- Implement audit trail for deduplicated records
- Review dedup strategy for policies with amendments

#### Phone/Address Selection
**Issue:** "Default" phone and address selection may not capture all relevant data  
**Current State:** Only "default" phone/address loaded; multiple addresses/phones ignored  
**Impact:** Secondary contact information unavailable; claims communication limited to primary contact  
**Recommendation:** 
- Load all phone/address records (not just default)
- Implement hierarchy/priority system for contact preference
- Support multiple contact records per insured

---

### C. Recommended Data Validation Checks

#### 1. Verify All ClassCodes Map to Valid Code Set
**Check:** Validate all Claim.ClassCode values exist in valid classification master  
**Query:** Count claims with ClassCode='8889' (default value count)  
**Threshold:** <5% of claims should be defaults  
**Action:** Review claims with default codes; manually classify if needed  

#### 2. Validate All Vehicle VINs Present
**Check:** Verify Vehicle.VIN is populated and matches VIN format  
**Query:** Count vehicles with NULL or empty VIN  
**Threshold:** 100% (zero nulls acceptable only for certain vehicle types)  
**Action:** Reject claim records without valid VIN or flag for manual verification  

#### 3. Check Provider/Entity Resolution Completeness
**Check:** Verify Payment.PayeeID is populated (not NULL or 0)  
**Query:** Count payments with NULL or zero PayeeID  
**Threshold:** <2% of payments should have NULL payee  
**Action:** Implement Provider lookup and mandatory validation  

#### 4. Audit Reserve Calculation Logic
**Check:** Verify Reserve.ReserveAmount = sum(CurrentReserveAdjAmount, ExpenseReserveAdjAmount)  
**Query:** Compare loaded reserves to source calculations  
**Threshold:** 100% match (zero variance acceptable)  
**Action:** Reconcile any discrepancies; audit reserve load procedure

#### 5. Verify Jurisdiction Code Mapping Completeness
**Check:** Validate Claim.JurisdictionID is populated via valid lookup  
**Query:** Count claims with unmapped JurisdictionCode  
**Threshold:** <1% of claims should have NULL jurisdiction  
**Action:** Investigate missing codes; add to Jurisdiction master if needed

#### 6. Validate Phone/Address Dedup Logic
**Check:** Spot-check that "default" phone/address selection matches business rules  
**Query:** Compare selected default records against full phone/address set  
**Threshold:** Confirm logic aligns with business requirements  
**Action:** Review and document dedup criteria; adjust if needed

---

## 5. TABLE STRUCTURE SUMMARY

### Master Data (Reference Tables)

These tables define the core business entities, dimensions, and classifications used throughout the system.

**Core Business Entities:**
- **Policy:** Policy header records; central hub for coverage and claim linkage
  - Columns: PolicyID (PK), PolicyNumber, InsurerID (FK), InsuredID (FK), PolicyTypeCode, Premium, InceptionDate, etc.
  
- **Insured:** Policyholders (individuals or organizations)
  - Columns: InsuredID (PK), InsuredName1, Address, City, State, ZipCode, TaxID, PhoneNumber, Email, InsuredTypeCode, etc.
  
- **Insurer:** Insurance companies providing coverage
  - Columns: InsurerID (PK), InsurerCode, InsurerName, Address, City, State, ZipCode, Contact info, etc.

**Policy Dimension Tables:**
- **PolicyPeriod:** Time periods during which a policy is effective
  - Columns: PolicyPeriodID (PK), PolicyID (FK), PeriodStartDate, PeriodEndDate, IsCurrent, etc.
  
- **PolicyPeriodUnit:** Units (vehicles, locations) covered under a policy period
  - Columns: PolicyPeriodUnitID (PK), PolicyPeriodID (FK), UnitType, UnitExternalKey, etc.

**Vehicle-Related Master Data:**
- **Vehicle:** Physical vehicles covered under policies
  - Columns: VehicleID (PK), VIN, VehicleYear, VehicleTypeID (FK), MakeID (FK), ModelID (FK), LicensePlate, State, Mileage, etc.
  
- **VehicleType:** Master data for vehicle classifications (Truck, Car, Tractor, Trailer, etc.)
  - Columns: VehicleTypeID (PK), VehicleTypeCode, VehicleTypeDesc, etc.
  
- **VehicleMake:** Master data for vehicle manufacturers
  - Columns: MakeID (PK), VehicleMakeCode, VehicleMakeDesc, etc.
  
- **VehicleModel:** Master data for vehicle models
  - Columns: ModelID (PK), MakeID (FK), VehicleModelCode, VehicleModelDesc, etc.

**Driver-Related Master Data:**
- **Driver:** Driver information including licensing and contact details
  - Columns: DriverID (PK), AddressBookID (FK), DriverLicenseNumber, DriverLicenseState, DateOfBirth, FirstName, LastName, etc.
  
- **AddressBook:** Central entity reference linking parties (insureds, drivers, vendors)
  - Columns: AddressBookID (PK), EntityTypeCode, ExternalKey, Name, IsActive, etc.
  
- **Contact:** Contact information for entities (phone, email, fax, address)
  - Columns: ContactID (PK), AddressBookID (FK), ContactType, Value, IsPrimary, etc.

**Coverage-Related Master Data:**
- **Coverage:** Specific coverages applied to policies
  - Columns: CoverageID (PK), PolicyPeriodID (FK), CoverageTypeID (FK), CoverageLimitAmount, DeductibleAmount, EffectiveDate, ExpirationDate, etc.
  
- **CoverageType:** Master data for types of coverage (Liability, Collision, Comprehensive, etc.)
  - Columns: CoverageTypeID (PK), CoverageTypeCode, CoverageTypeDesc, etc.

---

### Transaction Data (Fact Tables)

These tables record claim-related events and financial transactions.

**Claim-Related Transactions:**
- **Claim:** Claim header record
  - Columns: ClaimID (PK), ClaimNumber, PolicyID (FK), PolicyPeriodID (FK), LossDate, LossTime, JurisdictionID (FK), ClassCode, ClaimStatus, etc.
  
- **Claimant:** Individual or entity with a claim under a policy
  - Columns: ClaimantID (PK), ClaimID (FK), ClaimantName, ClaimantStatus, TotalGrossIncurred, AddressBookID (FK), etc.
  
- **ClaimantCoverage:** Maps claimants to coverage types under which claims are filed
  - Columns: ClaimantCoverageID (PK), ClaimantID (FK), CoverageID (FK), CoverageAmount, IsActive, etc.

**Financial Transactions:**
- **Payment:** Financial payments made for claims
  - Columns: PaymentID (PK), ClaimantID (FK), PaymentType, Amount, CheckDate, CheckNumber, PayeeTypeCode, PayeeID (FK), FromDate, ThroughDate, DueDate, Approved, etc.
  
- **Reserve:** Reserved amounts set aside for claims
  - Columns: ReserveID (PK), ClaimantID (FK), ReserveTypeID (FK), ReserveAmount, ProcessedDate, IsCurrent, Notes, etc.

**Relationship Bridges:**
- **VehicleClaim:** Links vehicles to claims
  - Columns: VehicleClaimID (PK), VehicleID (FK), ClaimID (FK), Role, etc.
  
- **VehiclePolicy:** Links vehicles to policies for coverage tracking
  - Columns: VehiclePolicyID (PK), VehicleID (FK), PolicyID (FK), SequenceNumber, EffectiveDate, ExpirationDate, etc.
  
- **VehicleDriverPolicy:** Associates drivers with vehicles under a specific policy
  - Columns: VehicleDriverPolicyID (PK), VehicleID (FK), DriverID (FK), PolicyID (FK), DriverRank, IsIncluded, EffectiveDate, ExpirationDate, etc.

---

### Staging/Integration (ETL Layer)

**Raw Import Tables (OOIDA_ETLRAW.raw.*):**
- raw.Policy, raw.Claim, raw.ClaimPayment, raw.ClaimReserve
- raw.Consumer, raw.Address, raw.Phone
- raw.Entity, raw.BusAutoVehicle, raw.BusAutoDrivers
- raw.PolicyArticle

**Staging Tables with SCD Type 2 (OOIDA_ETLSTG.stg.*):**
- stg.Policy, stg.Claim, stg.ClaimPayment, stg.ClaimReserve
- stg.Consumer, stg.Address, stg.Phone
- stg.Entity, stg.BusAutoVehicle, stg.BusAutoDrivers
- stg.PolicyArticle
- stg.vw_PolicyDedup (deduplicated policy view)

**SCD Type 2 Columns in Staging:**
- EffectiveStartDate, EffectiveEndDate, IsCurrent, BatchId, InsertedBy, UpdatedBy, InsertedDate, UpdatedDate

---

## 6. QUICK REFERENCE

### Key Database Connections

| Database | Purpose | Host | Schema Examples |
|---|---|---|---|
| OOIDA_ETLRAW | Raw OOIDA import | [Server] | raw.* |
| OOIDA_ETLSTG | Staging with SCD Type 2 | [Server] | stg.* |
| OOIDA_ClaimsXpress | Production CXP database | [Server] | dbo.* |

### Key SSIS Package

| Package Name | Purpose | Frequency | Location |
|---|---|---|---|
| Load OOIDA Claims Data.ispac | Loads OOIDA export files to raw.* tables | As needed | Integration Services Catalog |

### Key Stored Procedures

| Procedure | Purpose | Runs Against | Dependencies |
|---|---|---|---|
| usp_LoadMaster | Applies SCD Type 2 transformation | OOIDA_ETLSTG | raw.* tables |
| usp_LoadCXP* (25+ procs) | Transform and load to production | OOIDA_ClaimsXpress | stg.* tables |

### Key External Key Compositions

| Entity | ExternalKey Format | Example |
|---|---|---|
| Vehicle | PolNo + ';' + Lob + ';' + SeqNo + ';PL' | POL123;AUTO;01;PL |
| Driver | PolNo + ';' + Lob + ';' + SeqNo | POL123;AUTO;01 |
| Insured | Consumer.CustCode | CUST456789 |

---

## 7. DOCUMENT CHANGE HISTORY

| Date | Version | Author | Changes |
|---|---|---|---|
| 2026-11-25 | 1.0 | Documentation System | Initial comprehensive documentation |

---

**Document End**
