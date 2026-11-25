# ClaimXPress (CXP) Database Schema and OOIDA Integration Documentation

**Generated:** 2026-11-25  
**Purpose:** Comprehensive documentation of CXP database schema, OOIDA integration, master data, and data mappings

---

## Table of Contents
1. [Overview](#overview)
2. [Key SQL Data Loading Procedures](#key-sql-data-loading-procedures)
3. [Core Database Tables](#core-database-tables)
4. [OOIDA Integration Architecture](#ooida-integration-architecture)
5. [Master Data vs Transaction Data](#master-data-vs-transaction-data)
6. [Data Mapping and Transformation Logic](#data-mapping-and-transformation-logic)
7. [OOIDA Source System Configuration](#ooida-source-system-configuration)

---

## Overview

ClaimXPress (CXP) is an insurance claims management system with comprehensive data integration from OOIDA (Owner-Operator Independent Drivers Association). The system manages:

- **Insurance Line:** Line 5 (Commercial Auto/Trucking Insurance)
- **Source System:** OOIDA_TruckPolicyClaims database
- **Staging Database:** OOIDA_ETLSTG (staging/ETL database)
- **Target Database:** OOIDA_ClaimsXpress (operational)

---

## Key SQL Data Loading Procedures

### Location
**Primary Path:** `C:\Code\ClaimsXPress\Scripts\SQL\`

### Master Data Loading (Reference/Lookup Tables)

| Procedure Name | Purpose | Source | Target Table |
|---|---|---|---|
| `usp_LoadCXPVehicleType` | Load vehicle type master data | `stg.BusAutoVehicle.VehicleType` | `dbo.VehicleType` |
| `usp_LoadCXPVehicleMake` | Load vehicle make/manufacturer | `stg.BusAutoVehicle.VehMake` | `dbo.VehicleMake` |
| `usp_LoadCXPVehicleModel` | Load vehicle model data | `stg.BusAutoVehicle.VehModel` | `dbo.VehicleModel` |
| `usp_LoadCXPCoverageType` | Load coverage type master data | Staging tables | `dbo.CoverageType` |
| `usp_LoadCXPInsurer` | Load insurer entities | `stg.Entity` | `dbo.Insurer` |

### Core Transaction Data Loading

| Procedure Name | Purpose | Source | Target Table |
|---|---|---|---|
| `usp_LoadCXPPolicy` | Load insurance policies | `stg.vw_PolicyDedup` | `dbo.Policy` |
| `usp_LoadCXPPolicyPeriod` | Load policy periods | `stg.PolicyArticle` | `dbo.PolicyPeriod` |
| `usp_LoadCXPPolicyPeriodUnit` | Load policy period coverage units | Staging tables | `dbo.PolicyPeriodUnit` |
| `usp_LoadCXPVehiclePolicy` | Load vehicle-policy relationships | `stg.BusAutoVehicle` | `dbo.Vehicle` |
| `usp_LoadCXPVehicleDriverPolicy` | Load vehicle-driver assignments | `stg.BusAutoDrivers` | Relationship tables |

### Party Data Loading

| Procedure Name | Purpose | Source | Target Table |
|---|---|---|---|
| `usp_LoadCXPInsured` | Load insured entities (policyholders) | `stg.Insured` | `dbo.Insured` |
| `usp_LoadCXPDriver` | Load drivers associated with policies | `stg.BusAutoDrivers` | `dbo.Driver` |
| `usp_LoadCXPAddressBook` | Load master address book entries | Multiple sources | `dbo.AddressBook` |
| `usp_LoadCXPDriverAddressBook` | Load driver address book entries | `stg.BusAutoDrivers` | `dbo.AddressBook` |
| `usp_LoadCXPInsuredLocation` | Load insured location data | `stg.Insured` | Location tables |
| `usp_LoadCXPInsuredSCD` | Load insured Slowly Changing Dimension | `stg.Insured` | SCD tables |
| `usp_LoadCXPContact` | Load contact information | Multiple sources | `dbo.Contact` |

### Claim and Coverage Data Loading

| Procedure Name | Purpose | Source | Target Table |
|---|---|---|---|
| `usp_LoadCXPClaim` | Load claim header records | `stg.Claim` | `dbo.Claim` |
| `usp_LoadCXPClaimant` | Load claimant records | `stg.Claimant` | `dbo.Claimant` |
| `usp_LoadCXPVehicleClaim` | Load vehicle-claim relationships | `stg.BusAutoVehicle` | Vehicle-claim joins |
| `usp_LoadCXPCoverage` | Load coverage records | Coverage staging | `dbo.Coverage` |
| `usp_LoadCXPClaimantCoverage` | Load claimant-coverage relationships | Coverage staging | `dbo.ClaimantCoverage` |

### Financial Data Loading

| Procedure Name | Purpose | Source | Target Table |
|---|---|---|---|
| `usp_LoadCXPReserve` | Load reserve records | `stg.ClaimReserve` | `dbo.Reserve` |
| `usp_LoadCXPPayment` | Load payment records | Staging tables | `dbo.Payment` |

### Utility/Logging

| Procedure Name | Purpose |
|---|---|
| `usp_LoadMaster` | Master orchestration procedure for all loads |
| `usp_MigrationLog_Start` | Log migration start events |
| `usp_MigrationLog_End` | Log migration end events |
| `usp_MigrationLog_Error` | Log migration errors |

---

## Core Database Tables

### Party/Entity Tables

**AddressBook** - Master address directory
- AddressBookID (PK)
- ExternalKey (source identifier)
- Address Line 1, 2
- City, County, State, ZipCode
- Phone, Fax, Email
- EnteredBy, EntryDate, UpdatedBy, UpdatedDate

**Insured** - Policyholders/entities
- InsuredID (PK)
- ExternalKey (source ID, e.g., CustCode)
- Full Name / Organization Name
- TaxID / FEIN
- Contact info (Phone, Fax, Email)
- Address (Line 1, 2, City, County, State, Zip)
- Entity Type (Individual 'I' or Corporate 'C')

**Driver** - Licensed drivers
- DriverID (PK)
- AddressBookID (FK to AddressBook)
- ExternalKey (PolNo;Lob;SeqNo)
- Included flag
- Unlisted flag
- UpdatedBy, UpdatedDate

**Contact** - Contact records linked to claims/parties
- ContactID (PK)
- Contact Type (Physician, Employer, etc.)
- Party reference (InsuredID, EmployerID, etc.)

### Policy/Coverage Tables

**Policy** - Insurance policy records
- PolicyID (PK)
- PolicyNumber
- InsurerID (FK)
- InsuredID (FK)
- InsuranceLineID = 5 (Commercial Auto)
- PolicyTypeCode = 'AUTO'
- InceptionDate
- PreviousPolicyNumber
- Premium
- ProducerCode
- ExternalKey (source identifier)

**PolicyPeriod** - Coverage periods within policies
- PolicyPeriodID (PK)
- PolicyID (FK)
- PeriodStartDate
- PeriodEndDate
- Article/Coverage information

**PolicyPeriodUnit** - Coverage units (line items) within periods
- PolicyPeriodUnitID (PK)
- PolicyPeriodID (FK)
- UnitType (Vehicle, etc.)
- Coverage limits and deductibles

**VehiclePolicy** - Vehicle-to-policy associations
- VehiclePolicyID (PK)
- VehicleID (FK)
- PolicyID (FK)
- ExternalKey (PolNo;Lob;SeqNo;PL)

**VehicleDriverPolicy** - Driver-to-vehicle assignments
- Relationship table linking drivers to vehicles on policies

### Vehicle/Asset Tables

**Vehicle** - Company/insured vehicles
- VehicleID (PK)
- ExternalKey
- VIN
- VehicleYear
- VehicleMakeID (FK)
- VehicleModelID (FK)
- VehicleTypeID (FK)
- LicensePlate
- State (Registration)
- Mileage/Odometer
- CustomMake, CustomModel (if not in lookup)

**VehicleType** - Vehicle classification (master data)
- VehicleTypeID (PK)
- VehicleTypeDesc
- InsuranceLineID = 5
- Active flag

**VehicleMake** - Vehicle manufacturer (master data)
- VehicleMakeID (PK)
- VehicleMakeDesc
- NcicCode
- InsuranceLineID = 5
- Active flag

**VehicleModel** - Vehicle model (master data)
- VehicleModelID (PK)
- VehicleMakeID (FK)
- VehicleModelDesc
- Active flag

### Claim Tables

**Claim** - Claim header records
- ClaimID (PK)
- PolicyID (FK)
- PolicyPeriodID (FK)
- ClaimNumber
- LossDate, LossTime
- JurisdictionID (FK)
- ClassCode / ManualClassCode
- ExaminerCode / ClaimsAssistantCode
- Injury details (InjuryLocationID, BusinessNatureID, etc.)
- Injury address (Address1, Address2, City, State, Zip, County)
- Injury location description
- ExternalKey
- EnteredBy, EntryDate, UpdatedBy, UpdatedDate

**Claimant** - Injured/affected party on claim
- ClaimantID (PK)
- ClaimID (FK)
- ClaimantType (Injured, Dependent, etc.)
- Person details (Name, DOB, SSN, etc.)
- Address information
- Relationship to insured
- Marital status, occupation

**ClaimantCoverage** - Claimant-to-coverage eligibility
- ClaimantCoverageID (PK)
- ClaimantID (FK)
- CoverageID (FK)
- Status
- Effective dates

**Coverage** - Coverage type records for claims
- CoverageID (PK)
- CoverageTypeID (FK)
- CoverageCode / Description
- CoverageLimitAmount
- DeductibleAmount

**CoverageType** - Coverage type master data
- CoverageTypeID (PK)
- CoverageTypeDesc
- CoverageTypeCode
- InsuranceLineID = 5

**VehicleClaim** - Vehicle-claim relationships
- Relationship table linking vehicles to claims

### Financial Tables

**Reserve** - Reserve amounts for claims
- ReserveID (PK)
- ClaimantID (FK)
- ReserveTypeID (FK)
- ProcessedDate
- ReserveAmount (current amount, previous amount)
- Comments
- ExternalKey

**ReserveType** - Reserve classification (master data)
- ReserveTypeID (PK)
- ReserveTypeCode ('EXPENSE', 'INDEMNITY', etc.)
- ReserveTypeDesc
- ParentID (hierarchical)
- InsuranceLineID = 5

**Payment** - Payment records
- PaymentID (PK)
- ClaimantID / ClaimID (FK)
- PaymentType
- PaymentAmount
- PaymentDate
- Payee information
- Payment method

---

## OOIDA Integration Architecture

### OOIDA Data Flow Overview

```
OOIDA_TruckPolicyClaims (Source)
		↓
   [SSIS Package]
		↓
OOIDA_ETLSTG (Staging)
  - stg.BusAutoVehicle
  - stg.BusAutoDrivers
  - stg.PolicyArticle
  - stg.Claim
  - stg.Claimant
  - stg.ClaimReserve
  - stg.vw_PolicyDedup
  - etc.
		↓
[usp_LoadCXP* Procedures]
		↓
OOIDA_ClaimsXpress (Target)
  - dbo.Vehicle
  - dbo.Driver
  - dbo.Policy
  - dbo.Claim
  - dbo.Claimant
  - dbo.Reserve
  - etc.
```

### SSIS Package Location

**Location:** `C:\Code\ClaimsXPress\SSIS Package\Ispac\Load OOIDA Claims Data.ispac`

**Deployment:** `C:\Code\ClaimsXPress\UAT Deployment Scripts\SSISDeployment\Packages\`

**Package Name:** "Load OOIDA Claims Data"
**Project Name:** "OOIDA_ETL"
**Folder:** "OOIDA_ETL" (in SSISDB)

### Configuration Files

**Main Config:** `C:\Code\ClaimsXPress\UAT Deployment Scripts\SSISDeployment\Config\RunOOIDAETLConfig.xml`

**Configuration Contents:**
```xml
<Config>
  <DTExecPath>C:\Program Files (x86)\Microsoft SQL Server\160\DTS\Binn\DTExec.exe</DTExecPath>
  <Server>BO2PATOIDASQL01</Server>
  <Use32Bit>true</Use32Bit>
  <Folder>OOIDA_ETL</Folder>
  <Project>Load OOIDA Claims Data</Project>
  <Parameters>
	<Parameter name="ServerName" value="BO2PATOIDASQL01.patriot.local" />
	<Parameter name="OOIDADBName" value="OOIDA_TruckPolicyClaims" />
	<Parameter name="StagingDBName" value="OOIDA_ETLSTG" />
	<Parameter name="TargetDBName" value="OOIDA_ClaimsXpress" />
	<Parameter name="CheckpointFolderPath" value="D:\OOIDA Data Integration\CheckpointFile\" />
	<Parameter name="SSISExecutionLogFilePath" value="D:\OOIDA Data Integration\Logs\" />
	<Parameter name="PolicyFilePath" value="D:\OOIDA Data Integration\SourceData\PolicyCustCode\..." />
	<Parameter name="EntityFilePath" value="D:\OOIDA Data Integration\SourceData\Access DBs\Entity\..." />
	<Parameter name="TruckPolicyFilePath" value="D:\OOIDA Data Integration\SourceData\Access DBs\Truck Policy\..." />
	<Parameter name="TruckPolicyClaimsFilePath" value="D:\OOIDA Data Integration\SourceData\Access DBs\Truck Claims\..." />
  </Parameters>
</Config>
```

### Execution Scripts

**PowerShell Runner:** `C:\Code\ClaimsXPress\Scripts\Shell\Run-OOIDA.ps1`

Executes SSIS package via DTExec with parameters from config file.

**Database Creation:** `C:\Code\ClaimsXPress\Scripts\Shell\Create-OOIDA_ETL DB.ps1`

Creates and initializes OOIDA_ETLSTG staging database.

---

## Master Data vs Transaction Data

### Master Data (Reference/Lookup Tables)

These tables load from source once and rarely change:

1. **Vehicle Masters:**
   - `VehicleType` - loaded via `usp_LoadCXPVehicleType`
   - `VehicleMake` - loaded via `usp_LoadCXPVehicleMake`
   - `VehicleModel` - loaded via `usp_LoadCXPVehicleModel`

2. **Coverage Masters:**
   - `CoverageType` - loaded via `usp_LoadCXPCoverageType`

3. **Financial Masters:**
   - `ReserveType` - master data for reserve categorization
   - `InsuranceLine` - insurance line of business (Line 5 = Commercial Auto)

4. **Entity Masters:**
   - `Insurer` - insurance company entities
   - `Jurisdiction` - jurisdictional codes

**Loading Characteristics:**
- Simple INSERT (no UPDATE)
- Deduplication on key fields
- Filter: `WHERE NOT EXISTS` (insert only new records)

### Transaction Data (Operational/Detail Tables)

These tables load frequently with both INSERT and UPDATE:

1. **Parties/Entities:**
   - `Insured` - policyholders (usp_LoadCXPInsured)
   - `Driver` - drivers (usp_LoadCXPDriver)
   - `AddressBook` / `DriverAddressBook` - addresses
   - `Contact` - contact records

2. **Policies:**
   - `Policy` - policy headers (usp_LoadCXPPolicy)
   - `PolicyPeriod` - coverage periods
   - `PolicyPeriodUnit` - coverage units

3. **Vehicles:**
   - `Vehicle` / `VehiclePolicy` - vehicles and policy relationships (usp_LoadCXPVehiclePolicy)
   - `VehicleDriverPolicy` - driver-vehicle assignments

4. **Claims:**
   - `Claim` - claim headers (usp_LoadCXPClaim)
   - `Claimant` - injured parties (usp_LoadCXPClaimant)
   - `ClaimantCoverage` - coverage eligibility
   - `Coverage` - coverage records for claims
   - `VehicleClaim` - vehicle-claim relationships

5. **Financial:**
   - `Reserve` - reserve amounts (usp_LoadCXPReserve)
   - `Payment` - payment records (usp_LoadCXPPayment)

**Loading Characteristics:**
- SQL MERGE operation (INSERT + UPDATE)
- Deduplication on key fields
- Compare: existing vs source on multiple columns
- Change tracking via ExternalKey and UpdatedDate
- Conditional logic for data validation and defaults

---

