**Documentation Generated:** 2026-11-25

---

## Directory Structure

```
C:\Code\ClaimsXPress\
├── Scripts\
│   ├── SQL\                           [24 data loading procedures]
│   │   ├── usp_LoadCXP*.sql          [Master data & transaction loaders]
│   │   ├── ClaimCount.sql
│   │   ├── ClaimPayment.sql
│   │   ├── usp_LoadMaster.sql        [Orchestrator]
│   │   └── usp_MigrationLog_*.sql    [Logging procedures]
│   │
│   └── Shell\                         [Execution & deployment scripts]
│       ├── Run-OOIDA.ps1             [Execute SSIS packages]
│       ├── Create-OOIDA_ETL DB.ps1   [Initialize staging DB]
│       └── ...
│
├── SSIS Package\
│   └── Ispac\
│       └── Load OOIDA Claims Data.ispac
│
├── UAT Deployment Scripts\
│   ├── SSISDeployment\
│   │   ├── Packages\
│   │   │   └── Load OOIDA Claims Data.ispac
│   │   └── Config\
│   │       └── RunOOIDAETLConfig.xml [Master configuration]
│   │
│   └── Scripts\
│       ├── SQL\
│       │   ├── Generate OOIDA_ETLSTG Database.sql
│       │   └── Create SQL Job Run OOIDA Claims Data Load.sql
│       └── PowerShell\
│           ├── Run-OOIDA.ps1
│           └── Create-OOIDA_ETL DB.ps1
│
├── Systema.Sims\
│   ├── Databases-ClientSchemas\       [Schema definitions for all LOBs]
│   │   ├── 01-acm/                   [ACM schema]
│   │   ├── 02-bhhc/                  [BHHC schema]
│   │   ├── 03-ebix/                  [EBIX schema]
│   │   ├── 04-gcm/                   [GCM schema]
│   │   ├── 05-mob/                   [Mobile schema]
│   │   ├── 06-plm/                   [PLM schema]
│   │   └── 07-hai/                   [HAI schema]
│   │
│   ├── Systema.Sims.BusinessObjects\
│   │   └── Claims\                    [129 C# entity classes]
│   │       ├── Claim.cs
│   │       ├── Claimant.cs
│   │       ├── Driver.cs
│   │       ├── Insured.cs
│   │       ├── Policy.cs
│   │       ├── Vehicle.cs
│   │       ├── Coverage.cs
│   │       ├── Reserve.cs
│   │       ├── Payment.cs
│   │       ├── AddressBook.cs
│   │       ├── Contact.cs
│   │       └── ... [120+ more classes]
│   │
│   ├── API.DataContract\
│   │   ├── Claim\
│   │   │   ├── InsuredDriver.cs
│   │   │   ├── InsuredVehicle.cs
│   │   │   ├── AdditionalInsured.cs
│   │   │   └── ... [20 contract classes]
│   │   ├── Policy\
│   │   │   ├── InsuredReference.cs
│   │   │   ├── AdditionalInsuredInfo.cs
│   │   │   └── ... [5+ contract classes]
│   │   └── Common\
│   │       └── Insured.cs
│   │
│   ├── API.Service\
│   │   ├── Claim\Mappers\
│   │   │   ├── AdditionalInsuredMapper.cs
│   │   │   ├── DriverMapper.cs
│   │   │   └── ... [mappers for entities]
│   │   ├── Policy\
│   │   │   └── ... [policy service classes]
│   │   └── ... [other service classes]
│   │
│   └── Systema.Sims.Web\
│       ├── Claims\Controls\
│       │   ├── InsuredEditor.ascx.cs
│       │   ├── InsuredPropertyPicker.aspx.cs
│       │   ├── InsuredVehiclePicker.aspx.cs
│       │   ├── DriverEditor.ascx.cs
│       │   └── AdditionalInsuredEditor.ascx.cs
│       └── ... [ASPX UI controls]
│
└── Build\, QA\, Install\              [Build & deployment artifacts]
```

---

## SQL Data Loading Procedures (24 Total)

### Location
`C:\Code\ClaimsXPress\Scripts\SQL\`

### Master Data Loaders (Simple INSERT)

1. **usp_LoadCXPVehicleType.sql** (34 lines)
   - Source: `stg.BusAutoVehicle.VehicleType`
   - Target: `dbo.VehicleType`
   - Operation: INSERT DISTINCT
   - Dedup: WHERE NOT EXISTS

2. **usp_LoadCXPVehicleMake.sql** (30 lines)
   - Source: `stg.BusAutoVehicle.VehMake`
   - Target: `dbo.VehicleMake`
   - Operation: INSERT DISTINCT
   - Dedup: WHERE NOT EXISTS

3. **usp_LoadCXPVehicleModel.sql**
   - Source: `stg.BusAutoVehicle.VehModel`
   - Target: `dbo.VehicleModel`
   - Operation: INSERT DISTINCT

4. **usp_LoadCXPCoverageType.sql**
   - Source: Coverage staging tables
   - Target: `dbo.CoverageType`
   - Operation: INSERT master data

### Core Transaction Loaders (MERGE)

5. **usp_LoadCXPPolicy.sql** (199 lines)
   - Source: `stg.vw_PolicyDedup`
   - Target: `dbo.Policy`
   - Operation: MERGE (INSERT/UPDATE)
   - Joins: Entity (via BrokCode), Insured (via CustCode)
   - Key Fields: PolicyNumber, InsurerID, InsuredID, Premium, ProducerCode
   - Dedup: PolicyNumber (via view)

6. **usp_LoadCXPInsured.sql** (337 lines)
   - Source: `stg.Insured`
   - Target: `dbo.Insured`
   - Operation: MERGE (INSERT/UPDATE)
   - Transformations: CustType ('O'/'I') → EntityType ('C'/'I')
   - Key Fields: ExternalKey (CustCode), Name, Address, TaxID, Contact info
   - Joins: Multiple staging tables for name/address components

7. **usp_LoadCXPDriver.sql** (300 lines)
   - Source: `stg.BusAutoDrivers`
   - Target: `dbo.Driver`
   - Operation: Conditional UPDATE/INSERT
   - ExternalKey: PolNo;Lob;SeqNo (address book key)
   - Joins: AddressBook (via ExternalKey)
   - Logic: Updates if changed, inserts if missing

8. **usp_LoadCXPVehiclePolicy.sql** (200+ lines)
   - Source: `stg.BusAutoVehicle`
   - Target: `dbo.Vehicle`
   - Operation: MERGE (INSERT/UPDATE)
   - ExternalKey: PolNo;Lob;SeqNo;PL
   - Dedup: VIN + PolNo with ROW_NUMBER
   - Joins: VehicleType, VehicleMake, VehicleModel lookups
   - Custom Fields: CustomMake, CustomModel if lookup fails

9. **usp_LoadCXPVehicleDriverPolicy.sql**
   - Source: `stg.BusAutoDrivers`
   - Target: Vehicle-driver relationship tables
   - Operation: MERGE relationships
   - Links vehicles to drivers on policies

10. **usp_LoadCXPClaim.sql** (374 lines)
	- Source: `stg.Claim`
	- Target: `dbo.Claim`
	- Operation: MERGE (INSERT/UPDATE)
	- Joins: PolicyArticle (ClassCode), Jurisdiction
	- Key Fields: ClaimNumber, LossDate, LossAddress, ClassCode, ExaminerCode
	- Defaults: LossTime = '12:00 AM', ExaminerCode = 'OOIDA Conversion'
	- Dedup: Drivers via ROW_NUMBER (use ranked driver for reference)

11. **usp_LoadCXPClaimant.sql**
	- Source: `stg.Claimant`
	- Target: `dbo.Claimant`
	- Operation: MERGE (INSERT/UPDATE)
	- Key Fields: ClaimantType, Name, DOB, SSN, Relationship to insured
	- FK Ref: ClaimID

12. **usp_LoadCXPVehicleClaim.sql** (272 lines)
	- Source: `stg.BusAutoVehicle`
	- Target: Vehicle-claim relationship tables
	- Operation: Relationship MERGE
	- Joins: PolicyArticle, ClaimProduct

### Party/Address Loaders

13. **usp_LoadCXPAddressBook.sql**
	- Source: Multiple sources
	- Target: `dbo.AddressBook`
	- Operation: MERGE
	- Master address directory for all parties

14. **usp_LoadCXPDriverAddressBook.sql**
	- Source: `stg.BusAutoDrivers`
	- Target: `dbo.AddressBook`
	- Operation: Address records for drivers

15. **usp_LoadCXPInsuredLocation.sql**
	- Source: `stg.Insured`
	- Target: Location tables
	- Operation: MERGE insured locations

16. **usp_LoadCXPInsuredSCD.sql**
	- Source: `stg.Insured`
	- Target: Slowly Changing Dimension tables
	- Operation: Track insured attribute history

17. **usp_LoadCXPContact.sql**
	- Source: Multiple sources
	- Target: `dbo.Contact`
	- Operation: MERGE contact records

### Coverage Loaders

18. **usp_LoadCXPCoverage.sql**
	- Source: Coverage staging tables
	- Target: `dbo.Coverage`
	- Operation: MERGE coverage records

19. **usp_LoadCXPClaimantCoverage.sql**
	- Source: Coverage staging tables
	- Target: `dbo.ClaimantCoverage`
	- Operation: MERGE claimant-coverage eligibility

### Financial Loaders

20. **usp_LoadCXPReserve.sql** (245 lines)
	- Source: `stg.ClaimReserve`
	- Target: `dbo.Reserve`
	- Operation: MERGE (INSERT/UPDATE)
	- Joins: ReserveType lookup CTE
	- Dedup: ClaimantID, ReserveTypeID, ProcessedDate, ReserveAmount
	- Logic: IF ExpenseReserveType is empty → ReserveTypeID='5502' ELSE '5501'

21. **usp_LoadCXPPayment.sql**
	- Source: Staging tables
	- Target: `dbo.Payment`
	- Operation: MERGE payment records

### Utility Loaders

22. **usp_LoadMaster.sql**
	- Master orchestrator procedure
	- Calls all usp_LoadCXP* procedures in sequence
	- Coordinates transaction across all loads

23. **usp_MigrationLog_Start.sql**
	- Log migration start
	- Records: PackageName, TaskName, source/target paths, timestamp

24. **usp_MigrationLog_End.sql**
	- Log migration completion
	- Records: success, row counts

25. **usp_MigrationLog_Error.sql**
	- Log any migration errors
	- Records: error details, source/target info

### Additional Scripts

26. **ClaimCount.sql** - Query to count claims loaded
27. **ClaimPayment.sql** - Query payment summary

---

## Configuration Files

### Main OOIDA Configuration

**File:** `UAT Deployment Scripts\SSISDeployment\Config\RunOOIDAETLConfig.xml`

```xml
Configuration Parameters:
- DTExecPath: C:\Program Files (x86)\Microsoft SQL Server\160\DTS\Binn\DTExec.exe
- Server: BO2PATOIDASQL01
- Use32Bit: true (SQL Server 2016 DTExec)
- Folder: OOIDA_ETL (SSISDB folder)
- Project: Load OOIDA Claims Data
- StagingDBName: OOIDA_ETLSTG
- TargetDBName: OOIDA_ClaimsXpress
- OOIDADBName: OOIDA_TruckPolicyClaims
- CheckpointFolderPath: D:\OOIDA Data Integration\CheckpointFile\
- SSISExecutionLogFilePath: D:\OOIDA Data Integration\Logs\
- PolicyFilePath: D:\OOIDA Data Integration\SourceData\PolicyCustCode\Policy Cust Code.xlsx
- EntityFilePath: D:\OOIDA Data Integration\SourceData\Access DBs\Entity\standard_access_conversion_tables_version_25 - Consumers.accdb
- TruckPolicyFilePath: D:\OOIDA Data Integration\SourceData\Access DBs\Truck Policy\standard_access_conversion_tables_version_25_Truck Policy_1.accdb
- TruckPolicyClaimsFilePath: D:\OOIDA Data Integration\SourceData\Access DBs\Truck Claims\standard_access_conversion_tables_version_25_Truck Policy Claims.accdb
```

---

## SSIS Package Details

### Package Location
- **Primary:** `C:\Code\ClaimsXPress\SSIS Package\Ispac\Load OOIDA Claims Data.ispac`
- **Deployment:** `C:\Code\ClaimsXPress\UAT Deployment Scripts\SSISDeployment\Packages\Load OOIDA Claims Data.ispac`

### Package Name
`Load OOIDA Claims Data`

### Project
`OOIDA_ETL` (deployed to SSISDB folder)

### Databases Connected
1. **OOIDA_TruckPolicyClaims** (Source) - OOIDA system
2. **OOIDA_ETLSTG** (Staging) - ETL working database
3. **OOIDA_ClaimsXpress** (Target) - CXP operational database

### Key Source Tables (Staging Layer - stg schema)
- `stg.BusAutoVehicle` - Business auto vehicle master
- `stg.BusAutoDrivers` - Business auto drivers
- `stg.PolicyArticle` - Policy article/coverage records
- `stg.Claim` - Claim header records
- `stg.Claimant` - Claimant records
- `stg.ClaimReserve` - Reserve records
- `stg.ClaimProduct` - Claim product details
- `stg.Entity` - Entity/broker master
- `stg.Insured` - Insured/policyholder records
- `stg.vw_PolicyDedup` - Deduplicated policy view
- `stg.Contact` - Contact information

---

## PowerShell Execution Scripts

### Run-OOIDA.ps1

**Locations:**
- `C:\Code\ClaimsXPress\Scripts\Shell\Run-OOIDA.ps1`
- `C:\Code\ClaimsXPress\UAT Deployment Scripts\Scripts\PowerShell\Run-OOIDA.ps1`

**Parameters:**
- `$ConfigPath` - Path to RunOOIDAETLConfig.xml
- `$Package` - Specific package name to run (optional)

**Function:** Executes SSIS package via DTExec with server and project parameters

```powershell
Example Usage:
Run-OOIDA.ps1 -ConfigPath "D:\OOIDA Data Integration\SSISDeployment\Config\RunOOIDAETLConfig.xml"
Run-OOIDA.ps1 -ConfigPath [...] -Package "Load OOIDA Claims Data"
```

### Create-OOIDA_ETL DB.ps1

**Locations:**
- `C:\Code\ClaimsXPress\Scripts\Shell\Create-OOIDA_ETL DB.ps1`
- `C:\Code\ClaimsXPress\UAT Deployment Scripts\Scripts\PowerShell\Create-OOIDA_ETL DB.ps1`

**Function:** Creates and initializes OOIDA_ETLSTG staging database with schema

---

## SQL Deployment Scripts

### Generate OOIDA_ETLSTG Database

**Location:** `UAT Deployment Scripts\Scripts\SQL\Generate OOIDA_ETLSTG Database.sql`

**Purpose:** Creates staging database schema with all required staging tables

### Create SQL Job Run OOIDA Claims Data Load

**Location:** `UAT Deployment Scripts\Scripts\SQL\Create SQL Job Run OOIDA Claims Data Load.sql`

**Purpose:** Creates SQL Server Agent job to automatically run OOIDA load process

---

## C# Entity and Service Classes

### Business Object Entities (129 Classes)

**Location:** `Systema.Sims\Systema.Sims.BusinessObjects\Claims\`

**Core Entity Classes:**
- `Claim.cs` - Claim entity
- `Claimant.cs` - Injured/affected party
- `Driver.cs` - Driver entity
- `Insured.cs` - Policyholder entity
- `Policy.cs` - Insurance policy
- `Vehicle.cs` - Vehicle asset
- `Coverage.cs` - Coverage record
- `Reserve.cs` - Financial reserve
- `Payment.cs` - Payment record
- `AddressBook.cs` - Address master

**Related Entity Classes (120+):**
- `Attachment.cs`, `Notepad.cs`, `Diary.cs`
- `Injury.cs`, `ManagedCare.cs`, `Medicare.cs`
- `Litigation.cs`, `Subrogation.cs`, `Lien.cs`
- `PaymentEntity.cs`, `ProcessPayment.cs`
- `PermanentImpairment.cs`, `ReducedEarning.cs`
- `SearchClaim.cs`, `SearchPayment.cs`, `SearchCustomControl.cs`
- And many more...

### API Data Contracts (25+ Classes)

**Location:** `Systema.Sims\API.DataContract\`

**Claim Contracts:**
- `AdditionalInsured.cs`, `AdditionalInsuredAttributes.cs`, `AdditionalInsuredForCreateClaim.cs`
- `InsuredDriver.cs`, `InsuredVehicle.cs`, `InsuredVehicleForCreateClaim.cs`
- `DriverDetailsForCreateClaim.cs`, `DriverAttributes.cs`
- `Claimant/InsuredProperty.cs`, `Claimant/InsuredVehicle.cs`

**Policy Contracts:**
- `PolicyInquiry/InsuredReference.cs`
- `PolicyVerification/AdditionalInsuredInfo.cs`, `AdditionalInsuredInfoAttributes.cs`, `AdditionalInsuredInfoRelationships.cs`
- `PolicyVerification/InsuredPropertyInfo.cs`
- `PolicyVerification/InsuredVehicleInfo.cs`

**Common Contracts:**
- `Common/Insured.cs` - Insured API contract

### API Service and Mappers (10+ Classes)

**Location:** `Systema.Sims\API.Service\`

**Claim Mappers:**
- `Claim/Mappers/AdditionalInsuredMapper.cs` - Maps additional insured entities
- `Claim/Mappers/ClaimCreate/AdditionalInsuredForCreateClaimMapper.cs`
- `Claim/Mappers/DriverMapper.cs` - Maps driver data

**Helper Classes:**
- `Policy/Helpers/AdditionalInsuredWithRelationships.cs`
- `Policy/Helpers/InsuredPropertyInfoWithRelationships.cs`
- `Policy/PolicyInsured.cs`

### Web UI Controls (10+ Classes)

**Location:** `Systema.Sims\Systema.Sims.Web\Claims\`

**Control Classes:**
- `Controls/InsuredEditor.ascx.cs` - Insured editor control
- `Controls/InsuredPropertyPicker.aspx.cs` - Property picker
- `Controls/InsuredVehiclePicker.aspx.cs` - Vehicle picker
- `Controls/DriverEditor.ascx.cs` - Driver editor
- `Lines/AS/Controls/AdditionalInsuredEditor.ascx.cs`
- `InsuredManager.aspx.cs` - Insured management page

---

## Schema Definition Files

### Schema Directories Structure

**Location:** `Systema.Sims\Databases-ClientSchemas\`

**Available Schemas (7 LOBs):**

| Schema | Folder | Line of Business |
|---|---|---|
| ACM | 01-acm | Auto Claims Management |
| BHHC | 02-bhhc | Behavioral Health & Healthcare Claims |
| EBIX | 03-ebix | Electronic Business Information Exchange |
| GCM | 04-gcm | General Claims Management |
| MOB | 05-mob | Mobile Claims Processing |
| PLM | 06-plm | Property Loss Management |
| HAI | 07-hai | Health & Accident Insurance |

### Schema File Structure (Typical for Each LOB)

```
{LOB}/
├── Init/
│   ├── 00-Schema/
│   │   ├── 00-Start_SchemaCreation.sql
│   │   ├── 01-{LOB}.Schema.sql
│   │   └── 02-End_SchemaCreation.sql
│   ├── 01-Functions/
│   │   ├── 00-Start_FunctionsCreation.sql
│   │   └── 01-End_FunctionsCreation.sql
│   ├── 02-Tables/
│   │   ├── 00-Start_TablesCreation.sql
│   │   └── 01-End_TablesCreation.sql
│   ├── 03-Views/
│   │   ├── 00-Start_ViewsCreation.sql
│   │   └── 01-End_ViewsCreation.sql
│   ├── 04-StoredProcedures/
│   │   ├── 00-Start_StoredProceduresCreation.sql
│   │   ├── 01-{LOB}.*_StoredProcedure.sql [1-50+ procedures]
│   │   └── {N}-End_StoredProceduresCreation.sql
│   ├── 05-Data/
│   │   ├── 00-Start_DataCreation.sql
│   │   └── 01-End_DataCreation.sql
│   └── 06-Miscellaneous/
│       ├── 00-Start_MiscellaneousCreation.sql
│       └── 01-End_MiscellaneousCreation.sql
│
└── DBScripts/
	└── {Version}/
		└── CXP_{Version}_*_*.sql [Version-specific patches]
```

### Schema File Counts

- **Total Schema Files:** 279+
- **01-ACM:** ~50 files (auto claims)
- **02-BHHC:** ~60 files (health/workers comp)
- **03-EBIX:** ~40 files (insurance exchange)
- **04-GCM:** ~15 files (general claims)
- **05-MOB:** ~20 files (mobile)
- **06-PLM:** ~15 files (property)
- **07-HAI:** ~30+ files (health & accident)

### OOIDA-Specific Schema

OOIDA uses primarily **ACM schema** (Auto Claims Management) with **InsuranceLineID = 5** (Commercial Auto).

---

## Related Source Files

### DataDepotMapping Class

**Location:** `Systema.Sims\Systema.Sims.Tools\CXPMultiflex\Library\DataDepotMapping\DataDepotMappingRecord.cs`

**Purpose:** Maps data depot configurations for external data exports

---

## Summary Statistics

| Category | Count | Notes |
|---|---|---|
| SQL Data Loading Procedures | 24 | Master + Transaction + Utility |
| SQL Schema Files | 279+ | 7 LOBs × 40+ files each |
| Configuration Files | 2 | Main OOIDA config + variants |
| PowerShell Scripts | 4 | Run & create deployment scripts |
| C# Business Entity Classes | 129 | Core + related entities |
| C# API Data Contract Classes | 25+ | Claim, Policy, Common contracts |
| C# Service & Mapper Classes | 10+ | Service and mapping helpers |
| C# Web UI Controls | 10+ | ASPX controls for claims |
| Databases | 3 | Source (OOIDA), Staging (ETLSTG), Target (ClaimsXpress) |
| SSIS Packages | 1 | Load OOIDA Claims Data |
| Staging Tables | 15+ | stg.* tables for all data types |

---

## Key Integration Points

### Source System: OOIDA
- **Full Name:** Owner-Operator Independent Drivers Association Claims System
- **Database:** OOIDA_TruckPolicyClaims
- **Data Types:** Truck policies, drivers, vehicles, claims, reserves, payments
- **Insurance Line:** Commercial Auto (Trucking)

### Staging System: OOIDA_ETLSTG
- **Purpose:** ETL transformation and data quality staging
- **Tables:** stg.* (all source tables replicated)
- **Process:** SSIS package loads from OOIDA_TruckPolicyClaims
- **Checkpoint Support:** Resumable from checkpoints

### Target System: OOIDA_ClaimsXpress
- **Purpose:** Operational claims management database
- **Tables:** dbo.* (CXP normalized schema)
- **Processes:** usp_LoadCXP* procedures transform and load
- **API:** RESTful services via API.Service layer
- **UI:** ASP.NET Web Forms controls

---

## Deployment & Execution Flow

```
1. CONFIGURATION SETUP
   └─ RunOOIDAETLConfig.xml (parameters and paths)

2. DATABASE PREPARATION
   └─ Create-OOIDA_ETL DB.ps1
   └─ Generates OOIDA_ETLSTG schema

3. SSIS PACKAGE EXECUTION
   └─ Run-OOIDA.ps1
   └─ Executes: Load OOIDA Claims Data
   └─ Extracts from OOIDA_TruckPolicyClaims → OOIDA_ETLSTG

4. SQL TRANSFORMATION & LOAD
   └─ usp_LoadMaster
	  ├─ usp_LoadCXPVehicleType (master)
	  ├─ usp_LoadCXPVehicleMake (master)
	  ├─ usp_LoadCXPVehicleModel (master)
	  ├─ usp_LoadCXPCoverageType (master)
	  ├─ usp_LoadCXPInsurer (master)
	  ├─ usp_LoadCXPInsured
	  ├─ usp_LoadCXPDriver
	  ├─ usp_LoadCXPPolicy
	  ├─ usp_LoadCXPVehiclePolicy
	  ├─ usp_LoadCXPVehicleDriverPolicy
	  ├─ usp_LoadCXPClaim
	  ├─ usp_LoadCXPClaimant
	  ├─ usp_LoadCXPVehicleClaim
	  ├─ usp_LoadCXPCoverage
	  ├─ usp_LoadCXPClaimantCoverage
	  ├─ usp_LoadCXPReserve
	  └─ usp_LoadCXPPayment
   └─ Loads from OOIDA_ETLSTG → OOIDA_ClaimsXpress

5. LOGGING & VALIDATION
   ├─ usp_MigrationLog_Start (begin)
   ├─ MERGE operations (track changes)
   ├─ usp_MigrationLog_End (completion)
   └─ usp_MigrationLog_Error (if errors)

6. PUBLICATION
   └─ OOIDA_ClaimsXpress ready for CXP application
   └─ API services retrieve data via C# layer
   └─ Web UI displays via ASP.NET controls
```

---

