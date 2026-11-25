# ClaimXPress (CXP) OOIDA Integration - Complete Documentation Index

**Generated:** 2026-11-25  
**Purpose:** Master index and quick reference guide for CXP database schema, OOIDA integration, and data architecture

---

## Documentation Files Created

This comprehensive documentation set includes 3 detailed markdown files:

### 1. **CXP_DATABASE_SCHEMA_DOCUMENTATION.md**
   - Database overview and architecture
   - SQL data loading procedures (24 procedures listed)
   - Core database tables and their columns
   - OOIDA integration architecture
   - Master data vs transaction data classification

### 2. **CXP_DATA_MAPPING_AND_TRANSFORMATION.md**
   - Detailed data mapping from OOIDA source → CXP target
   - Transformation logic for each major entity
   - Mapping patterns and conventions
   - Validation and error handling
   - Entity models and C# business objects

### 3. **CXP_OOIDA_FILE_INVENTORY.md**
   - Complete file directory structure
   - Detailed inventory of all 24 SQL procedures
   - Configuration files and their contents
   - SSIS package information
   - PowerShell execution scripts
   - C# classes (entities, contracts, mappers, UI controls)
   - Schema definition files for 7 lines of business
   - Deployment flow diagram

---

## Quick Reference

### Key Databases
| Database | Purpose | Type |
|---|---|---|
| OOIDA_TruckPolicyClaims | Source system | OOIDA operational |
| OOIDA_ETLSTG | ETL staging | Transformation layer |
| OOIDA_ClaimsXpress | Target system | CXP operational |

### Data Flow Summary
```
OOIDA Source → [SSIS Package] → OOIDA_ETLSTG (staging)
										↓
						[SQL usp_LoadCXP* Procedures]
										↓
						OOIDA_ClaimsXpress (target)
```

### Primary SQL Procedures
- **Master Data:** usp_LoadCXPVehicleType, VehicleMake, VehicleModel, CoverageType, Insurer
- **Transaction Data:** usp_LoadCXPPolicy, Insured, Driver, Vehicle, Claim, Claimant, Coverage, Reserve, Payment
- **Orchestrator:** usp_LoadMaster (calls all procedures in sequence)
- **Logging:** usp_MigrationLog_Start, _End, _Error

### Insurance Line Identifier
- **InsuranceLineID = 5** = Commercial Auto (OOIDA/Trucking)
- Used as filter in all procedures for data segregation

---

## Essential Files Locations

### SQL Scripts
```
C:\Code\ClaimsXPress\Scripts\SQL\
├── usp_LoadCXP*.sql (24 data loading procedures)
├── usp_LoadMaster.sql (orchestrator)
└── usp_MigrationLog_*.sql (logging)
```

### Configuration
```
C:\Code\ClaimsXPress\UAT Deployment Scripts\SSISDeployment\Config\
└── RunOOIDAETLConfig.xml (master configuration)
```

### SSIS Package
```
C:\Code\ClaimsXPress\SSIS Package\Ispac\
└── Load OOIDA Claims Data.ispac
```

### Execution Scripts
```
C:\Code\ClaimsXPress\Scripts\Shell\
├── Run-OOIDA.ps1 (execute SSIS package)
└── Create-OOIDA_ETL DB.ps1 (initialize staging DB)
```

### C# Classes
```
C:\Code\ClaimsXPress\Systema.Sims\
├── Systema.Sims.BusinessObjects\Claims\ (129 entity classes)
├── API.Service\ (service layer & mappers)
├── API.DataContract\ (API contracts)
└── Systema.Sims.Web\Claims\ (UI controls)
```

### Database Schema
```
C:\Code\ClaimsXPress\Systema.Sims\Databases-ClientSchemas\
├── 01-acm\ (Auto Claims)
├── 02-bhhc\ (Workers Comp)
├── 03-ebix\ (Insurance Exchange)
├── 04-gcm\ (General Claims)
├── 05-mob\ (Mobile)
├── 06-plm\ (Property)
└── 07-hai\ (Health & Accident)
```

---

## Key Master Data Tables

| Table | Purpose | Load Procedure | Cardinality |
|---|---|---|---|
| VehicleType | Vehicle classification | usp_LoadCXPVehicleType | ~10 types |
| VehicleMake | Vehicle manufacturer | usp_LoadCXPVehicleMake | ~100+ makes |
| VehicleModel | Vehicle model | usp_LoadCXPVehicleModel | ~1000+ models |
| CoverageType | Coverage classification | usp_LoadCXPCoverageType | ~20-30 types |
| Insurer | Insurance companies | usp_LoadCXPInsurer | 1-5 insurers |
| Jurisdiction | Geographic jurisdictions | (lookup) | ~50+ jurisdictions |
| ReserveType | Reserve classification | (master data) | ~10-15 types |

---

## Key Transaction Data Tables

| Table | Purpose | Load Procedure | Relationship |
|---|---|---|---|
| Insured | Policyholders | usp_LoadCXPInsured | 1 or more policies |
| Policy | Insurance policies | usp_LoadCXPPolicy | 1-many claims |
| PolicyPeriod | Coverage periods | usp_LoadCXPPolicyPeriod | 1-many units |
| Vehicle | Vehicles on policy | usp_LoadCXPVehiclePolicy | 1-many claims |
| Driver | Drivers on policy | usp_LoadCXPDriver | 1-many vehicles |
| Claim | Claims | usp_LoadCXPClaim | 1-many claimants |
| Claimant | Injured parties | usp_LoadCXPClaimant | 1-many coverages |
| Coverage | Coverage records | usp_LoadCXPCoverage | 1-many claimants |
| Reserve | Financial reserves | usp_LoadCXPReserve | Per claimant |
| Payment | Payments | usp_LoadCXPPayment | Per claim/claimant |

---

## Mapping Conventions

### ExternalKey Format
Used throughout for source-to-target traceability:
```
Policy:        PolNo
Vehicle:       PolNo;Lob;SeqNo;PL
Driver:        PolNo;Lob;SeqNo
Claim:         ClaimNumber
Claimant:      ClaimNumber;ClaimantSeq
Reserve:       ClaimNumber;ClaimantSeq;ReserveType
Insured:       CustCode
```

### Entity Type Mapping
```
OOIDA CustType  →  CXP EntityType
'O' (Org)       →  'C' (Corporate)
'I' (Indiv)     →  'I' (Individual)
(null/other)    →  'C' (Default Corporate)
```

### Deduplication Patterns
- **Master Data:** `WHERE NOT EXISTS` (insert only new)
- **Transaction Data:** `ROW_NUMBER() OVER (PARTITION BY [...] ORDER BY [...])` (select top 1)
- **Policy:** Via `vw_PolicyDedup` view
- **Vehicle:** VIN + PolNo (by LOB DESC priority)
- **Driver:** PolNo (by SeqNo ASC)
- **Reserve:** Claimant + ReserveType + ProcessedDate (by amount DESC)

---

## SQL MERGE Pattern

All transaction procedures use this pattern:

```sql
BEGIN TRANSACTION
  MERGE TargetTable AS Target
  USING (
	-- source query with joins, transformations, deduplication
  ) AS Source
  ON Target.Key = Source.Key
  WHEN MATCHED AND conditions_changed THEN
	UPDATE SET columns = Source.columns
  WHEN NOT MATCHED THEN
	INSERT (columns) VALUES (Source.columns)
  OUTPUT action INTO #MergeOutput;

IF @DebugOnly = 1
  ROLLBACK TRANSACTION
ELSE
  COMMIT TRANSACTION
```

**Features:**
- Conditional UPDATE (only if columns changed)
- Automatic INSERT if new record
- OUTPUT tracking for counts
- DebugOnly mode for dry runs

---

## Common SQL Patterns

### 1. Dynamic SQL with QUOTENAME
```sql
SET @SQL = 'MERGE ' + QUOTENAME(@TargetDatabase) + '.dbo.TableName'
EXEC sp_executesql @SQL, N'@Param type', @Param
```

### 2. Deduplication with CTE
```sql
;WITH Ranked AS (
  SELECT *,
	ROW_NUMBER() OVER (PARTITION BY Key ORDER BY Priority DESC) AS rn
  FROM SourceTable
)
SELECT * FROM Ranked WHERE rn = 1
```

### 3. Null Handling
```sql
ISNULL(Field, '')    -- Empty string
ISNULL(Field, 0)     -- Zero
ISNULL(Field, 1)     -- One for flags
CAST(ISNULL(Field, '') AS NVARCHAR(MAX))
```

### 4. CASE for Transformations
```sql
CASE CustType
  WHEN 'O' THEN 'C'
  WHEN 'I' THEN 'I'
  ELSE 'C'
END AS EntityType
```

### 5. Conditional Logging
```sql
IF @DebugOnly <> 1
  EXEC dbo.usp_MigrationLog_Start @PackageName, @TaskName, ...
```

---

## Configuration Parameters

### RunOOIDAETLConfig.xml
Essential parameters for execution:

| Parameter | Example Value | Purpose |
|---|---|---|
| ServerName | BO2PATOIDASQL01.patriot.local | SQL Server instance |
| OOIDADBName | OOIDA_TruckPolicyClaims | Source database |
| StagingDBName | OOIDA_ETLSTG | Staging database |
| TargetDBName | OOIDA_ClaimsXpress | Target database |
| CheckpointFolderPath | D:\...\CheckpointFile\ | SSIS checkpoint location |
| SSISExecutionLogFilePath | D:\...\Logs\ | Log file location |
| PolicyFilePath | D:\...\Policy Cust Code.xlsx | Policy master file |
| EntityFilePath | D:\...\standard_access_*.accdb | Entity lookup Access DB |
| TruckPolicyFilePath | D:\...\Truck Policy_*.accdb | Truck policy Access DB |
| TruckPolicyClaimsFilePath | D:\...\Truck Claims.accdb | Truck claims Access DB |

---

## Execution Sequence

### Full Load Flow

1. **Prepare Configuration**
   - Set `RunOOIDAETLConfig.xml` parameters
   - Verify database connectivity

2. **Create Staging Database**
   ```powershell
   & .\Create-OOIDA_ETL DB.ps1 -ConfigPath "..."
   ```

3. **Run SSIS Package** (Extract → Staging)
   ```powershell
   & .\Run-OOIDA.ps1 -ConfigPath "..." -Package "Load OOIDA Claims Data"
   ```

4. **Execute Master Load Procedure** (Transform → Target)
   ```sql
   EXEC OOIDA_ClaimsXpress.dbo.usp_LoadMaster
	 @SourceDatabase = 'OOIDA_ETLSTG',
	 @TargetDatabase = 'OOIDA_ClaimsXpress',
	 @DebugOnly = 0  -- 1=test, 0=commit
   ```

5. **Monitor Logs**
   - Check SSIS execution logs: `D:\OOIDA Data Integration\Logs\`
   - Query migration log tables in target database

6. **Verify Data Quality**
   - Run validation queries (ClaimCount.sql, etc.)
   - Confirm row counts match expectations

---

## Key Numbers & Counts

| Item | Count | Notes |
|---|---|---|
| SQL Procedures | 24 | Data loading, orchestration, logging |
| Schema Files | 279+ | 7 LOBs, 40+ files each |
| Configuration Files | 2 | Main + variant configs |
| PowerShell Scripts | 4 | Execution & deployment |
| C# Entity Classes | 129 | Business objects in Claims |
| API Contracts | 25+ | Claim, Policy, Common |
| Service Classes | 10+ | Mappers & helpers |
| UI Controls | 10+ | ASPX controls |
| SSIS Packages | 1 | Main OOIDA load package |
| Staging Tables | 15+ | stg.* schema tables |
| Databases | 3 | Source, Staging, Target |
| Core Entity Types | 10 | Policy, Claim, Vehicle, etc. |
| Master Data Types | 5 | Vehicle, Coverage, Insurer, etc. |

---

## Troubleshooting Quick Reference

### Common Issues

| Issue | Likely Cause | Resolution |
|---|---|---|
| MERGE fails - FK violation | Child table loads before parent | Verify procedure execution order in usp_LoadMaster |
| Duplicate records inserted | Deduplication logic missing | Check WHERE NOT EXISTS or ROW_NUMBER filters |
| Data type mismatch | String length or type conversion | Review CAST/CONVERT in procedure source queries |
| Performance slow | Large table scans without indexes | Verify source/staging tables have indexes on join keys |
| Checkpoint resume fails | Checkpoint file corruption | Delete checkpoints, restart fresh |
| ExternalKey not mapping | Key format mismatch | Verify ExternalKey construction matches lookup expectations |

---

## Documentation Maintenance Notes

### When to Update
- SQL procedures added/removed
- Database schema changes
- Configuration parameter changes
- Entity model additions
- API contract changes
- Mapping logic updates

### Where to Update
1. CXP_DATABASE_SCHEMA_DOCUMENTATION.md → Core tables/procedures
2. CXP_DATA_MAPPING_AND_TRANSFORMATION.md → Transformation logic
3. CXP_OOIDA_FILE_INVENTORY.md → File locations/counts

### Version Control
- These docs should be version-controlled with SQL/C# code changes
- Update documentation in same PR/commit as code changes
- Reference commit/issue numbers in doc updates

---

## Related Resources

### Internal Documentation
- Database schema (SQL Server Management Studio)
- SSIS package design (Visual Studio / SSIS Designer)
- C# code comments (Visual Studio)
- System documentation (SharePoint/Wiki)

### External Resources
- OOIDA website and data dictionary
- CXP application user documentation
- SQL Server Books Online (MERGE syntax, etc.)
- SSIS best practices documentation

---

## Contact & Support

For questions or updates to this documentation:
1. Review the specific detail document (see documentation files above)
2. Check C# code comments in related classes
3. Review SQL procedure comments
4. Consult CXP system documentation
5. Contact database architect or development team

---

## Document Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-11-25 | Initial comprehensive documentation created |
| | | • 3 detailed markdown files |
| | | • 24 SQL procedures documented |
| | | • 129 C# classes cataloged |
| | | • Full OOIDA integration architecture |
| | | • Mapping and transformation patterns |
| | | • File inventory and structure |

---

**End of Documentation Index**

For detailed information, see the specific documentation files:
- `CXP_DATABASE_SCHEMA_DOCUMENTATION.md` - Schema details
- `CXP_DATA_MAPPING_AND_TRANSFORMATION.md` - Transformation logic
- `CXP_OOIDA_FILE_INVENTORY.md` - File locations & inventory

