================================================================================
				   CLAIMXPRESS (CXP) OOIDA INTEGRATION
					 COMPREHENSIVE DOCUMENTATION
================================================================================

DOCUMENTATION GENERATED: 2026-11-25

This comprehensive documentation set provides complete information about:
✓ ClaimXPress database schema
✓ OOIDA integration architecture
✓ Master data and transaction tables
✓ Data mappings and transformations
✓ SQL procedures and stored procedures
✓ C# entities and service classes
✓ File locations and structure
✓ Configuration and deployment

================================================================================
DOCUMENTATION FILES (4 Main Documents + This README)
================================================================================

1. CXP_DOCUMENTATION_INDEX.md (RECOMMENDED START HERE)
   - Master index and quick reference guide
   - Quick navigation for all topics
   - Key numbers and statistics
   - Troubleshooting quick reference
   - File locations at a glance
   START HERE if you want an overview

2. CXP_DATABASE_SCHEMA_DOCUMENTATION.md
   - Database overview and architecture
   - 24 SQL data loading procedures listed
   - Core database tables and columns
   - OOIDA integration architecture
   - Master vs transaction data classification
   READ THIS for schema details

3. CXP_DATA_MAPPING_AND_TRANSFORMATION.md
   - Detailed data mappings (OOIDA → CXP)
   - Field-by-field transformation logic
   - Mapping patterns and conventions
   - Validation and error handling
   - SQL merge patterns explained
   READ THIS to understand transformations

4. CXP_OOIDA_FILE_INVENTORY.md
   - Complete file directory structure
   - Detailed inventory of all 24 SQL procedures
   - Configuration files and their contents
   - SSIS package information
   - C# classes (entities, contracts, mappers, UI)
   - Schema definition files for all LOBs
   - Deployment flow diagram
   READ THIS to find specific files

================================================================================
QUICK FACTS
================================================================================

PROJECT:                 ClaimXPress (CXP) Insurance Claims Management System
INTEGRATION TYPE:        OOIDA (Owner-Operator Independent Drivers Association)
INSURANCE LINE:          Line 5 - Commercial Auto (Trucking)

SOURCE SYSTEM:           OOIDA_TruckPolicyClaims database
STAGING DATABASE:        OOIDA_ETLSTG (ETL transformation layer)
TARGET SYSTEM:           OOIDA_ClaimsXpress database

SQL PROCEDURES:          24 total (5 master data + 14 transaction + 5 utility)
DATABASE TABLES:         50+ in target schema
CONFIGURATION FILES:     2 (main + variant)
C# CLASSES:              174+ (129 entities + 25 contracts + 20 services)
SCHEMA FILES:            279+ (7 lines of business)

================================================================================
KEY LOCATIONS
================================================================================

SQL Procedures:
  C:\Code\ClaimsXPress\Scripts\SQL\usp_LoadCXP*.sql

Configuration:
  C:\Code\ClaimsXPress\UAT Deployment Scripts\SSISDeployment\Config\RunOOIDAETLConfig.xml

SSIS Package:
  C:\Code\ClaimsXPress\SSIS Package\Ispac\Load OOIDA Claims Data.ispac

PowerShell Scripts:
  C:\Code\ClaimsXPress\Scripts\Shell\Run-OOIDA.ps1

C# Classes:
  C:\Code\ClaimsXPress\Systema.Sims\Systema.Sims.BusinessObjects\Claims\
  C:\Code\ClaimsXPress\Systema.Sims\API.Service\
  C:\Code\ClaimsXPress\Systema.Sims\API.DataContract\

Database Schemas:
  C:\Code\ClaimsXPress\Systema.Sims\Databases-ClientSchemas\

================================================================================
DATA FLOW OVERVIEW
================================================================================

OOIDA_TruckPolicyClaims (Source)
		↓
   [SSIS Package]
		↓
OOIDA_ETLSTG (Staging Layer)
  - stg.BusAutoVehicle
  - stg.BusAutoDrivers
  - stg.PolicyArticle
  - stg.Claim
  - stg.Claimant
  - stg.ClaimReserve
  - Plus 10+ more staging tables
		↓
[usp_LoadCXP* SQL Procedures]
  - Transform with business logic
  - Join lookup tables (Vehicle, Coverage, etc.)
  - Merge insert/update operations
  - Track with ExternalKey
		↓
OOIDA_ClaimsXpress (Target)
  - dbo.Policy
  - dbo.Claim
  - dbo.Claimant
  - dbo.Vehicle
  - dbo.Driver
  - dbo.Reserve
  - dbo.Payment
  - Plus 20+ more operational tables
		↓
[C# Service Layer]
  - API.Service (RESTful endpoints)
  - Business objects
  - Data mappers
		↓
[ASP.NET Web UI]
  - Claims management interface
  - Policy verification
  - Payment processing

================================================================================
DOCUMENTATION STRUCTURE
================================================================================

Each document is organized by section:

SCHEMA DOCUMENTATION:
  • Overview and architecture
  • Key SQL procedures with purposes
  • Database table definitions
  • Field lists with types
  • Key relationships and foreign keys

TRANSFORMATION DOCUMENTATION:
  • Source-to-target field mappings
  • Data type conversions
  • Business logic and calculations
  • Deduplication patterns
  • Validation rules
  • Error handling

FILE INVENTORY:
  • Directory tree structure
  • File locations and paths
  • File counts and categories
  • Configuration parameter details
  • Deployment and execution flow

================================================================================
MASTER DATA TABLES (Reference/Lookup)
================================================================================

Loaded via simple INSERT (usp_LoadCXPVehicleType, etc.):
  ✓ VehicleType (vehicle classification)
  ✓ VehicleMake (manufacturer)
  ✓ VehicleModel (model)
  ✓ CoverageType (coverage classification)
  ✓ Insurer (insurance company)
  ✓ ReserveType (reserve categorization)
  ✓ Jurisdiction (geographic codes)
  ✓ InsuranceLine (line of business)

================================================================================
TRANSACTION DATA TABLES (Operational)
================================================================================

Loaded via MERGE operations (insert + update):
  ✓ Policy (insurance policies)
  ✓ PolicyPeriod (coverage periods)
  ✓ PolicyPeriodUnit (coverage units/items)
  ✓ Insured (policyholders)
  ✓ Driver (drivers on policies)
  ✓ Vehicle (vehicles on policies)
  ✓ Claim (claim headers)
  ✓ Claimant (injured parties)
  ✓ Coverage (coverage records)
  ✓ ClaimantCoverage (claimant-coverage eligibility)
  ✓ Reserve (financial reserves)
  ✓ Payment (payment records)
  ✓ AddressBook (master addresses)
  ✓ Contact (contact information)

================================================================================
COMMON SQL PATTERNS
================================================================================

DYNAMIC SQL WITH QUOTENAME:
  SET @SQL = 'MERGE ' + QUOTENAME(@TargetDatabase) + '.dbo.TableName'
  EXEC sp_executesql @SQL

DEDUPLICATION WITH CTE:
  WITH Ranked AS (
	SELECT *, ROW_NUMBER() OVER (PARTITION BY Key ORDER BY Priority DESC) AS rn
	FROM SourceTable
  )
  SELECT * FROM Ranked WHERE rn = 1

MERGE PATTERN (All transaction loads):
  BEGIN TRANSACTION
	MERGE TargetTable
	USING (source query)
	ON Target.Key = Source.Key
	WHEN MATCHED AND conditions THEN UPDATE ...
	WHEN NOT MATCHED THEN INSERT ...
	OUTPUT action INTO #MergeOutput
  COMMIT/ROLLBACK based on @DebugOnly flag

EXTERNAL KEY FORMAT:
  Policy:    PolNo
  Vehicle:   PolNo;Lob;SeqNo;PL
  Driver:    PolNo;Lob;SeqNo
  Claim:     ClaimNumber
  Claimant:  ClaimNumber;ClaimantSeq
  Insured:   CustCode

================================================================================
EXECUTION SEQUENCE
================================================================================

1. SET CONFIGURATION
   Edit: RunOOIDAETLConfig.xml
   Update: ServerName, database names, file paths

2. CREATE STAGING DATABASE
   Run: Create-OOIDA_ETL DB.ps1
   Creates: OOIDA_ETLSTG schema

3. EXTRACT TO STAGING
   Run: Run-OOIDA.ps1 -Package "Load OOIDA Claims Data"
   SSIS loads: OOIDA_TruckPolicyClaims → OOIDA_ETLSTG (stg.* tables)

4. TRANSFORM AND LOAD
   Execute: usp_LoadMaster stored procedure
   Sequence:
	 - Master data first (VehicleType, Make, Model, Coverage, Insurer)
	 - Party data (Insured, Driver, Contact, Address)
	 - Policy data (Policy, PolicyPeriod, Vehicle)
	 - Claim data (Claim, Claimant, Coverage)
	 - Financial data (Reserve, Payment)

5. VERIFY AND PUBLISH
   Check: Migration logs and row counts
   Result: OOIDA_ClaimsXpress ready for application

================================================================================
KEY CONVENTIONS
================================================================================

INSURANCE LINE IDENTIFIER:
  InsuranceLineID = 5 (Commercial Auto / Trucking)
  Used to separate OOIDA data from other lines of business

ENTERED BY / UPDATED BY:
  Set to 'OOIDA Conversion' for all migrated records
  Identifies records from OOIDA integration process

EXTERNAL KEY:
  Traces record from source OOIDA system
  Format varies by entity type (see patterns above)
  Used for update detection and audit

DEBUG MODE:
  @DebugOnly = 1 (rollback, test run)
  @DebugOnly = 0 (commit, actual load)

STATUS DEFAULTS:
  Active: 1 (true)
  Included: '' (empty for drivers)
  Unlisted: 0 (false)

================================================================================
TROUBLESHOOTING
================================================================================

MERGE fails with foreign key violation:
  → Check procedure execution order in usp_LoadMaster
  → Master data must load before transaction data
  → Parent tables must load before child tables

Duplicate records inserted:
  → Verify WHERE NOT EXISTS or ROW_NUMBER filters
  → Check deduplication CTE logic

Data type mismatch errors:
  → Review CAST/CONVERT statements
  → Check string length constraints

Mapping fails (ExternalKey not found):
  → Verify ExternalKey format matches expectations
  → Check join conditions in MERGE source query

Checkpoint resume issues:
  → Delete checkpoint files in CheckpointFolderPath
  → Restart load from beginning

================================================================================
RELATED DOCUMENTATION
================================================================================

This documentation complements:
  • SQL Server Management Studio (schema view)
  • SSIS Designer (package design)
  • Visual Studio (C# code)
  • CXP Application documentation
  • OOIDA system documentation
  • Business requirements documentation

================================================================================
VERSION HISTORY
================================================================================

v1.0 - 2026-11-25
  Initial comprehensive documentation creation
  - Database schema documentation
  - Data mapping and transformation guide
  - File inventory and structure
  - Documentation index and quick reference

================================================================================
HOW TO USE THIS DOCUMENTATION
================================================================================

FOR QUICK OVERVIEW:
  1. Read: CXP_DOCUMENTATION_INDEX.md (this provides the overview)
  2. Jump to specific topics using table of contents

FOR DETAILED SCHEMA INFORMATION:
  1. Read: CXP_DATABASE_SCHEMA_DOCUMENTATION.md
  2. Find your table in core database tables section
  3. Review columns and relationships

FOR MAPPING QUESTIONS:
  1. Read: CXP_DATA_MAPPING_AND_TRANSFORMATION.md
  2. Find your entity in the mapping sections
  3. See field-by-field transformations

FOR FILE LOCATION QUESTIONS:
  1. Read: CXP_OOIDA_FILE_INVENTORY.md
  2. Use directory structure
  3. Find specific procedure or class

FOR TROUBLESHOOTING:
  1. Check: CXP_DOCUMENTATION_INDEX.md → Troubleshooting section
  2. Review: CXP_DATABASE_SCHEMA_DOCUMENTATION.md → Validation section
  3. Examine: CXP_DATA_MAPPING_AND_TRANSFORMATION.md → Error Handling section

================================================================================
GETTING HELP
================================================================================

If you can't find what you're looking for:

1. Check the specific documentation file contents
2. Search for keywords in SQL procedures
3. Review C# class comments in Visual Studio
4. Consult CXP system documentation
5. Contact the database architect or development team

================================================================================

Generated: 2026-11-25
Documentation Set: 4 comprehensive markdown files + this README
Total Documentation: ~61 KB
Procedures Documented: 24 SQL procedures
Classes Documented: 174+ C# classes
Tables Documented: 50+ database tables

All files are located in: C:\Code\

================================================================================
